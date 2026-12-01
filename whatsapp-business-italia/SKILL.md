---
name: whatsapp-business-italia
description: Guida pratica per integrare la WhatsApp Business Platform (Cloud API di Meta) per attività italiane (barbieri, parrucchieri, ristoranti, negozi, studi, palestre). Usala ogni volta che qualcuno deve collegare un numero WhatsApp a un software, mandare promemoria, conferme o promo su WhatsApp a clienti in Italia, stimare quanto costa (marketing, utility, authentication, service, prezzi in euro), scrivere o far approvare un modello di messaggio (template), capire il consenso/privacy (GDPR, art. 130 Codice privacy, Garante, STOP), configurare webhook e token, o risolvere errori tipo "messaggi fermi in coda", "Authentication Error", "i webhook non arrivano", "template rifiutato", codici 131047/131050/132001/190. Usala anche se l'utente dice solo "WhatsApp API", "Meta Business", "numero WhatsApp per il negozio", "mandare offerte su WhatsApp" o "posso scrivere ai vecchi clienti?", anche senza nominare la Cloud API.
---

# WhatsApp Business Platform per attività italiane

Esperienza pratica di chi ha portato online numeri veri per attività italiane, verificata sulla
documentazione ufficiale Meta all'1/12/2026. I numeri cambiano: Meta aggiorna i prezzi il 1° gennaio,
aprile, luglio e ottobre. Quando dai una cifra, di' la data della fonte e invita a ricontrollarla sul
link ufficiale prima di firmare preventivi.

## Come usare questa skill

1. Capisci la domanda e apri **solo** il file di riferimento che serve (tabella sotto).
2. Rispondi in modo pratico: passi concreti, cifre in euro con il conto fatto, cosa fare dopo.
3. Distingui sempre tra **fatto verificato** (con link), **esperienza sul campo** e **da verificare**.
   Non inventare limiti, prezzi o articoli di legge: se una fonte non lo conferma, dillo.
4. Sui temi di privacy aggiungi sempre: «Questa non è consulenza legale: per i casi concreti sentire un
   avvocato o il DPO».

| Domanda tipica | File |
|---|---|
| Come collego il numero? Token? App Meta? Coesistenza con l'app sul telefono? | `references/setup-meta.md` |
| Quanto costa? Promo a N clienti? Risposte gratis? | `references/costi-italia.md` |
| Posso scrivere ai vecchi clienti? Serve il consenso? STOP? | `references/consenso-privacy-italia.md` |
| Come scrivo il modello? Perché Meta lo rifiuta? «Leggi altro»? | `references/modelli-messaggio.md` |
| Messaggi fermi, errori, codici Meta, webhook muti | `references/errori-comuni.md` |
| Webhook, firma HMAC, doppioni, retry, finestra 24 h | `references/webhook-sicurezza.md` |

## Flusso decisionale rapido

- **Il cliente ha scritto per primo nelle ultime 24 h?** → puoi rispondere con testo libero (messaggio
  «service»). Altrimenti serve un **modello approvato** (template).
- **Il messaggio vende qualcosa** (offerta, sconto, «torna a trovarci»)? → categoria **marketing**:
  serve consenso specifico al marketing su WhatsApp. **Conferma/promemoria/ricevuta** di qualcosa che
  il cliente ha chiesto? → **utility**. **Codice OTP**? → **authentication**.
- **Numero nuovo o azienda non verificata?** → limite di **250 destinatari unici** in 24 h fuori dalla
  finestra di assistenza: una promo a 1.000 persone va divisa su più giorni.
- **Prova o produzione?** → il token mostrato nel pannello «API Setup» scade presto: in produzione serve
  il token di un **System User** (vedi setup).

## Checklist go-live (numero vero)

1. Account Meta Business dell'attività (non del fornitore), metodo di pagamento in Billing Hub
   (senza, dal 1/10/2026 i messaggi service oltre i 1.000 gratuiti non vengono consegnati).
2. Verifica dell'azienda avviata (serve per salire oltre 250 e per più template).
3. Numero dedicato registrato sulla Cloud API (o coesistenza tramite un fornitore, se il titolare vuole
   tenere l'app WhatsApp Business), nome visualizzato approvato, PIN a due passaggi annotato.
4. Token **System User** con `whatsapp_business_messaging` + `whatsapp_business_management`
   (+ `business_management`), salvato come segreto lato server, mai nel browser o nel repo.
5. Webhook HTTPS con certificato valido, verifica `hub.challenge`, firma `X-Hub-Signature-256`
   controllata, campo `messages` sottoscritto **e** `POST /<WABA_ID>/subscribed_apps` fatto.
6. Modelli approvati (un utility per promemoria, un marketing con footer STOP e pulsante «Stop promozioni»).
7. Registro consensi (chi, quando, come, per quale canale) e gestione STOP che toglie subito il cliente.
8. Prova end-to-end: un messaggio in arrivo, una risposta, un template, uno STOP, un errore simulato.
9. Invio graduale (rispetta il limite giornaliero), orari ragionevoli, monitoraggio della qualità.

## Tono

Chi chiede spesso non è tecnico (il titolare di un bar, un barbiere). Spiega con parole semplici, metti
le cifre in euro con il conto fatto, e indica il prossimo passo concreto.
