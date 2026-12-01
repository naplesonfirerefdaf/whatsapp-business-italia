# Errori comuni: sintomo → causa → soluzione

Codici dalla pagina ufficiale [WhatsApp error codes](https://developers.facebook.com/docs/whatsapp/cloud-api/support/error-codes)
(agg. 24/11/2026). Le righe segnate «campo» vengono da prove dal vivo.

## Prima di tutto: dove guardare

1. La **risposta HTTP** della chiamata `/messages` (errore immediato: token, parametri, template).
2. Il **webhook di stato** (`statuses[]`): `sent` → `delivered` → `read`, oppure `failed` con
   `errors[].code`. Molti errori (131026, 131049, 131050…) arrivano **solo** qui, non nella risposta HTTP.
3. I log del tuo server (senza token e senza testi dei clienti).

## Problemi tipici

| Sintomo | Causa probabile | Soluzione |
|---|---|---|
| **I messaggi restano in coda**, nessuno parte, nel log `Authentication Error` / codice `190` | Token temporaneo del pannello API Setup scaduto (campo: dopo ~24 h) | Token **System User** permanente (vedi `setup-meta.md`). Allarme su `190`/`0`: non riprovare all'infinito un errore di autenticazione. |
| Messaggi in coda, errore `131042` | Problema con il metodo di pagamento | Billing Hub: aggiungi/aggiorna la carta. Dal 1/10/2026 senza pagamento si fermano anche i service oltre i 1.000 gratis. |
| **I webhook non arrivano**, ma la verifica del callback è OK | App non iscritta al WABA (campo, 27/11 e 1/12/2026) | `POST /<WABA_ID>/subscribed_apps` → `{"success": true}`; controlla con `GET`. Verifica anche il campo `messages` spuntato. |
| Webhook arrivano ma il server li rifiuta tutti (401/403) | Firma calcolata sul JSON riformattato, o App Secret sbagliato | HMAC-SHA256 sul **corpo grezzo** con l'**App Secret** dell'app giusta (vedi `webhook-sicurezza.md`). |
| La verifica del callback fallisce | Non restituisci `hub.challenge` in chiaro, verify token diverso, certificato non valido | Rispondi 200 con il solo valore di `hub.challenge`; certificato TLS valido (no self-signed). |
| `131047` «More than 24 hours have passed…» | Testo libero fuori dalla finestra di 24 h | Usa un modello approvato. |
| `132001` template inesistente | Nome o **lingua** sbagliati, o non ancora approvato | Stesso nome e codice lingua (`it`) dell'approvazione; aspetta APPROVED. |
| `132000` | Numero di variabili diverso dal modello | Manda esattamente i parametri previsti. |
| `132012` | Parametri formattati male | Niente a capo/tabulazioni nelle variabili; tipo corretto. |
| `132015` / `132016` | Modello in pausa / disattivato per bassa qualità | Rivedi testo, destinatari e consenso; crea un modello nuovo migliore. |
| `131050` | Il cliente ha bloccato i messaggi marketing della tua attività | Trattalo come **STOP**: toglilo dal marketing. |
| `131049` «not delivered to maintain healthy ecosystem engagement» | Meta limita il marketing a quell'utente (troppi messaggi ricevuti / poco engagement) | Non riprovare subito; riduci frequenza; meglio contenuti più utili. Non addebitato se non consegnato. |
| `131026` impossibile consegnare | Il numero non ha WhatsApp, app troppo vecchia, termini non accettati | Segna il numero; eventualmente altro canale con il suo consenso. |
| `131048` | Limitazioni sul numero per troppi blocchi/segnalazioni come spam | Ferma le promo, controlla consensi e qualità del numero in WhatsApp Manager. |
| `131056` | Troppi messaggi allo stesso utente in poco tempo | Max 1 messaggio ogni 6 s allo stesso utente: metti in fila. |
| `130429` | Superato il throughput (default 80 msg/s per numero) | Rallenta e riprova con backoff. |
| `4` / `80007` | Limite di chiamate API dell'app / del WABA | Backoff, meno chiamate di lettura inutili. |
| `131031` / `368` | Account limitato o disattivato per violazione policy (o PIN a due passaggi errato per 131031) | WhatsApp Manager → stato account; ricorso; controlla PIN. |
| `133010` | Numero non registrato sulla piattaforma | Completa la registrazione del numero (con PIN). |
| `10` / `131005` | Permesso mancante o tolto | Rigenera il token con `whatsapp_business_messaging` + `whatsapp_business_management`; controlla le risorse assegnate al System User. |
| `131021` | Mittente e destinatario uguali | Prova da un altro telefono. |
| La promo «si ferma» a 250 persone al giorno | Limite di messaggistica del portfolio nuovo | Normale: invio su più giorni; verifica dell'azienda per salire a 2.000. |
| Messaggio lungo arriva con «Leggi altro» | Ipotesi campo: numero sconosciuto/non verificato + testo lungo su più paragrafi | Testo corto, un paragrafo (vedi `modelli-messaggio.md`). Non documentato da Meta. |
| Il titolare non vede più le chat sul telefono | Numero spostato sulla sola Cloud API | Normale senza coesistenza: le chat si leggono nel software. Valuta la coesistenza. |
| Doppie risposte allo stesso messaggio | Meta ritrasmette il webhook e il server lo elabora due volte | Idempotenza sull'id del messaggio (`wamid…`) con vincolo UNIQUE. |

## Regola d'oro sui retry

- **Riprova** (con backoff): errori di rete, timeout, HTTP 5xx, 429, `130429`, `131000` occasionale.
- **Non riprovare** (errore permanente → fuori coda e allarme): 4xx come `190`, `10`, `131047`, `131050`,
  `132000`, `132001`, `132012`, `132015`, `132016`, `131026`.
- Un messaggio fallito non deve sparire: salvalo con codice, tentativi e motivo (dead-letter) e mostralo
  nel pannello.
