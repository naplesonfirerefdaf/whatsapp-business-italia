# Modelli di messaggio (template)

Fonti: [Template components](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates/components)
(agg. 24/6/2026), [Template review](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-review)
(agg. 17/6/2026), [Template fundamentals](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
(agg. 21/5/2026). Verificato l'1/12/2026.

## Quando serve un modello

Per **iniziare** una conversazione o scrivere a chi non ti ha scritto nelle ultime 24 h serve sempre un
modello approvato. Dentro la finestra di 24 h puoi mandare testo libero.

## Limiti ufficiali

| Parte | Limite |
|---|---|
| Nome | minuscole, numeri e `_` (max 512 caratteri) |
| Intestazione testo | 60 caratteri, 1 variabile; oppure immagine/video/documento |
| Corpo | 1.024 caratteri |
| Piè di pagina (footer) | 60 caratteri |
| Pulsanti | max 10 in totale; risposta rapida: testo max 25 caratteri; max 2 pulsanti URL, max 1 telefono |
| Variabili | posizionali `{{1}}`, `{{2}}`… in ordine, oppure con nome `{{nome_cliente}}` |
| Modelli per account | 250 se il portfolio non è verificato; fino a 6.000 se verificato con nome approvato; max 100 creati all'ora |
| Revisione | fino a 24 h; ricorso possibile (con esempio), deciso entro 24 h |

## Perché Meta rifiuta (dalla pagina ufficiale)

- Il corpo **inizia o finisce con una variabile** («dangling parameters»). Lo abbiamo visto dal vivo: un
  corpo che finiva con `{{2}}` è stato rifiutato; aggiungendo una frase fissa in fondo è passato.
- **Troppe variabili per poche parole**: aggiungi testo fisso o togli variabili.
- Variabili con graffe sbagliate, non in sequenza (`{{1}}`, `{{2}}`, `{{5}}`), o con caratteri come `#`, `$`, `%`.
- Duplicato di un modello esistente (stesso corpo e footer).
- Contenuti contro la Commerce Policy o la Business Policy.

Esperienza sul campo (non in quella pagina): dentro una variabile **non mettere a capo** — il software
deve trasformare gli a capo in spazi e mostrarlo nell'anteprima. Un modello fatto solo di variabili non passa.

## Categorie: scegli bene

- **Marketing**: tutto ciò che promuove (offerte, novità, «ci manchi»). Costa di più e serve consenso marketing.
- **Utility**: conferma/promemoria/modifica di qualcosa che il cliente ha chiesto. Niente promo dentro:
  un utility con frasi promozionali rischia di essere riclassificato come marketing.
- **Authentication**: solo codici di accesso.

## Esempi generici (italiano, pronti da adattare)

### Promemoria appuntamento — Utility
```
Ciao {{1}}, ti ricordiamo l'appuntamento di {{2}} alle {{3}} da {{4}}.
Se non puoi venire, rispondi a questo messaggio e lo spostiamo.
```
Pulsanti risposta rapida: `Confermo` · `Devo spostarlo`
Esempi per Meta: `{{1}}`=Marco, `{{2}}`=giovedì 12 dicembre, `{{3}}`=15:30, `{{4}}`=Barberia Esempio.

### Conferma prenotazione tavolo — Utility
```
Prenotazione confermata per {{1}} persone, {{2}} alle {{3}}.
A presto! Per cambiare o annullare rispondi qui.
```

### Promo mensile corta — Marketing
```
Ciao {{1}}! {{2}}
Ti aspettiamo, a presto!
```
- Intestazione: immagine.
- Footer: `Rispondi STOP per non ricevere più promo`
- Pulsanti risposta rapida: `Mi interessa` · `Chiamatemi` · `Stop promozioni`
- La chiusura fissa «Ti aspettiamo, a presto!» serve solo a non far finire il corpo con una variabile.

## Pulsante STOP e footer

- Footer con l'istruzione di uscita + pulsante risposta rapida «Stop promozioni» che il **tuo webhook**
  tratta come STOP (arriva come messaggio di tipo `button` / `interactive` con il testo del pulsante).
- Meta propone anche pulsanti di opt-out marketing nei modelli: se li usi, gestisci comunque l'errore
  `131050` (utente che ha bloccato il marketing) come STOP.

## «Leggi altro» su messaggi lunghi

**Ipotesi dal campo, non documentata da Meta**: con un numero nuovo/sconosciuto al destinatario o non
verificato, WhatsApp può mostrare il messaggio tagliato con «Leggi altro» quando il testo è lungo e su più
paragrafi. Meta non pubblica una soglia. Prudenza pratica: corpo promo breve (indicativamente sotto i
160 caratteri), un solo paragrafo, il succo nella prima riga. Trattala come ipotesi da verificare sul
tuo numero.

## Qualità e pausa

Ogni modello attivo ha una qualità (in attesa, alta, media, bassa). Molti blocchi/segnalazioni o poche
letture → il modello va in **PAUSED** (errore `132015` se provi a usarlo) e, se succede troppe volte,
**DISABLED** (`132016`). Rimedi: mandare solo a chi ha dato consenso, testi utili e brevi, frequenza bassa.

## Inviare un modello (esempio minimo)

```http
POST https://graph.facebook.com/v27.0/<PHONE_NUMBER_ID>/messages
Authorization: Bearer <TOKEN>
Content-Type: application/json

{
  "messaging_product": "whatsapp",
  "to": "39XXXXXXXXXX",
  "type": "template",
  "template": {
    "name": "promemoria_appuntamento",
    "language": { "code": "it" },
    "components": [
      { "type": "body", "parameters": [
        { "type": "text", "text": "Marco" },
        { "type": "text", "text": "giovedì 12 dicembre" },
        { "type": "text", "text": "15:30" },
        { "type": "text", "text": "Barberia Esempio" }
      ]}
    ]
  }
}
```
Il codice lingua deve essere **esattamente** quello con cui il modello è stato approvato (`it`),
altrimenti errore `132001`. Il numero di parametri deve combaciare (`132000`).
