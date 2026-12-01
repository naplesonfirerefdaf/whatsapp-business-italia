# Webhook e sicurezza

Fonti: [Webhooks getting started](https://developers.facebook.com/docs/graph-api/webhooks/getting-started),
[WhatsApp webhooks](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/set-up-webhooks)
(agg. 4/11/2026), [Pricing — customer service window](https://developers.facebook.com/docs/whatsapp/pricing).

## Ciclo di vita

1. **Verifica (GET)**: Meta chiama l'URL con `hub.mode=subscribe`, `hub.verify_token`, `hub.challenge`.
   Se il token coincide con il tuo, rispondi **200** con il valore di `hub.challenge` (testo semplice).
2. **Eventi (POST)**: corpo JSON con `entry[].changes[].value` → `messages[]` (in arrivo),
   `statuses[]` (sent/delivered/read/failed), eventuali `message_echoes` (coesistenza, campo
   `smb_message_echoes`).
3. **Iscrizione**: campo `messages` spuntato nell'app **e** `POST /<WABA_ID>/subscribed_apps`
   (vedi `setup-meta.md`), altrimenti non arriva niente.

Requisiti Meta: HTTPS con certificato **valido** (no self-signed); payload fino a 3 MB; mTLS supportato.
Se non rispondi 200, Meta **ritenta con frequenza decrescente fino a 7 giorni**.

## Firma: X-Hub-Signature-256

Ogni POST ha l'header `X-Hub-Signature-256: sha256=<hex>`: HMAC-SHA256 del **corpo grezzo** con
l'**App Secret** dell'app.

Regole che evitano i bug più comuni:
- calcola l'HMAC sui **byte ricevuti**, prima di fare `JSON.parse` (riformattare il JSON cambia la firma);
- confronto **a tempo costante**;
- senza App Secret configurato il webhook resta **spento** (503), niente bypass «in sviluppo»;
- il segreto si legge da variabili d'ambiente dentro l'handler, mai scritto nel codice.

Esempio generico (Web Crypto, funziona su Workers/Node 20+):

```ts
async function firmaValida(rawBody: ArrayBuffer, header: string | null, appSecret: string) {
  if (!header?.startsWith("sha256=")) return false;
  const key = await crypto.subtle.importKey(
    "raw", new TextEncoder().encode(appSecret),
    { name: "HMAC", hash: "SHA-256" }, false, ["sign"],
  );
  const mac = new Uint8Array(await crypto.subtle.sign("HMAC", key, rawBody));
  const atteso = [...mac].map((b) => b.toString(16).padStart(2, "0")).join("");
  const ricevuto = header.slice(7);
  if (ricevuto.length !== atteso.length) return false;
  let diff = 0;
  for (let i = 0; i < atteso.length; i++) diff |= atteso.charCodeAt(i) ^ ricevuto.charCodeAt(i);
  return diff === 0;
}
```

## Idempotenza (Meta può mandare lo stesso evento più volte)

- Salva l'id del messaggio (`messages[].id`, `wamid…`) in una colonna **UNIQUE**; se l'inserimento va in
  conflitto è un doppione → rispondi 200 e non rielaborare.
- Per gli stati usa la coppia (id messaggio, stato).
- Rispondi **200 in fretta** (firma valida = 200) e fai il lavoro pesante dopo (coda, `waitUntil`):
  così Meta non ritrasmette per timeout. Gli errori interni li copre l'idempotenza.

## Invio in uscita: retry e dead-letter

| Esito | Retry? | Cosa fare |
|---|---|---|
| Rete / timeout | Sì | backoff (es. 250 ms → 500 ms → 1 s), poi coda di riprova |
| HTTP 429 / 5xx / `130429` | Sì | backoff; se persiste → dead-letter ritentabile |
| HTTP 4xx (≠ 429) | No | dead-letter **non** ritentabile + allarme (es. `190` token scaduto) |
| Successo | — | salva `messages[0].id` per legare gli stati in arrivo |

Regola: **mai perdere un messaggio** in silenzio. Ogni fallimento resta registrato con codice, tentativi
e prossimo tentativo, ed è visibile a chi gestisce il servizio.

## Finestra di assistenza (24 h)

- Si apre (e si riazzera) **ogni volta che il cliente scrive o chiama**. Dentro: testo libero, foto,
  vocali (messaggi service). Fuori: solo modelli approvati.
- Le reazioni con emoji: trattale con prudenza come apertura della finestra — **da verificare**; il
  comportamento sicuro è considerare aperta la finestra solo con messaggi veri del cliente.
- Mostra nel pannello «finestra aperta/chiusa» e spegni la casella di testo libero quando è chiusa.

## Multi-cliente (se gestisci più attività)

- Instrada per `metadata.phone_number_id`: è la chiave dell'attività. Numero sconosciuto → scarta e logga,
  **mai** un default che finisca su un'altra attività.
- Un token e un App Secret per app; segreti separati per ambiente (prova/produzione).

## Dati e log

- Non loggare testo dei messaggi né token. Maschera i numeri (`39***1234`).
- Scarica i media (foto, vocali) **dal server** con il token, controlla tipo e dimensione, e non passare
  mai il token al browser.
- Echo dei messaggi del titolare (coesistenza): salvali come messaggi dell'operatore, idempotenti sull'id,
  e metti in pausa l'automazione su quella chat per un po'.
