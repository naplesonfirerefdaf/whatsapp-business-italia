# Setup Meta: dal numero di prova al numero vero

Verificato sulla documentazione Meta l'1/12/2026. I menu dell'interfaccia Meta cambiano spesso nome:
se un'etichetta non corrisponde, cerca la funzione, non la parola esatta.

## Indice
1. Le scatole di Meta (glossario)
2. Passi per andare online
3. Token: prova vs produzione
4. Iscrivere l'app al WABA (subscribed_apps)
5. Numero: solo API o coesistenza con l'app
6. Versione Graph API
7. Limiti di invio e throughput

## 1. Le scatole di Meta

| Nome | Cos'è |
|---|---|
| Business portfolio (ex Business Manager) | L'azienda su Meta. Deve essere **dell'attività**, non del fornitore. |
| App Meta (developers.facebook.com) | Il «programma» che chiama le API e riceve i webhook. |
| WABA (WhatsApp Business Account, oggi anche «Messaging account») | Contiene numeri e modelli. Ha un `WABA_ID`. |
| Phone number ID | L'ID del numero da usare nelle chiamate `/<PHONE_NUMBER_ID>/messages`. Non è il numero di telefono. |
| System User | Utente «macchina» del portfolio che genera il token di produzione. |

## 2. Passi per andare online

1. **Portfolio dell'attività** con dati veri (ragione sociale, indirizzo, sito se c'è). Avvia la
   **verifica dell'azienda** (visura camerale o documento con P.IVA): serve per salire oltre il limite
   iniziale di invio e per avere più modelli (250 → 6.000 per account).
2. **Metodo di pagamento** in Billing Hub. Dal 1/10/2026, senza metodo di pagamento Meta consegna solo i
   1.000 messaggi service gratuiti del mese e poi si ferma.
3. **App Meta** di tipo Business con il prodotto WhatsApp. Il fornitore può lavorare come
   collaboratore del portfolio del cliente: le chiavi restano del cliente.
4. **Numero**: aggiungilo al WABA, verifica via SMS o chiamata, imposta il **PIN a due passaggi**
   (annotalo: serve per registrare o spostare il numero). Richiedi il **nome visualizzato**: Meta lo
   approva di solito in 1–2 giorni (esperienza sul campo, non è un tempo garantito).
5. **Token di produzione** (sezione 3) salvato come segreto lato server.
6. **Webhook** (vedi `webhook-sicurezza.md`) + **subscribed_apps** (sezione 4).
7. **Modelli** da far approvare (vedi `modelli-messaggio.md`): revisione fino a 24 h.
8. **Prova vera**: scrivi al numero da un telefono, rispondi, manda un template, scrivi STOP.

## 3. Token: prova vs produzione

- Il token che compare nel pannello **API Setup** dell'app è un **token utente temporaneo**: Meta dice
  che scade dopo poche ore e se ne genera uno nuovo ogni volta che apri la pagina.
  ([Access tokens](https://developers.facebook.com/documentation/business-messaging/whatsapp/access-tokens))
- **Lezione dal vivo (1/12/2026)**: con il token di prova, dopo circa 24 h le chiamate rispondono
  `Authentication Error` / codice `190` («access token has expired»). Se il software mette in coda e
  riprova, i messaggi **restano fermi in coda** senza che nessuno se ne accorga. Allarme su `190`, sempre.
- **Produzione**: token di un **System User**. Passi (dalla guida Meta):
  1. Impostazioni del portfolio → **Utenti di sistema** → Aggiungi (ruolo Admin o Dipendente).
  2. **Assegna risorse** → l'app con permesso di gestione completa (e il WABA).
  3. **Genera token** → scegli l'app, la scadenza (anche «mai») e i permessi
     `business_management`, `whatsapp_business_management`, `whatsapp_business_messaging`.
  4. Copialo una volta sola in un gestore di segreti (es. `wrangler secret put`, variabili del
     server). Mai nel codice, nel repo, nel browser o nei log.

## 4. Iscrivere l'app al WABA (subscribed_apps)

Senza questo passo **i webhook non arrivano**, anche se la verifica del callback è andata a buon fine e
il campo `messages` è spuntato (scoperto sul campo; la documentazione Meta lo prevede per i fornitori:
[Managing webhooks](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/manage-webhooks)).

```http
POST https://graph.facebook.com/v27.0/<WABA_ID>/subscribed_apps
Authorization: Bearer <TOKEN>
→ {"success": true}

GET https://graph.facebook.com/v27.0/<WABA_ID>/subscribed_apps
→ deve elencare la tua app
```

Si può fare anche da Graph API Explorer (app selezionata, permessi `whatsapp_business_management` +
`whatsapp_business_messaging`).

## 5. Numero: solo API o coesistenza con l'app

- **Solo Cloud API**: il numero non si usa più nell'app WhatsApp sul telefono; tutte le chat si leggono
  nel software. Le vecchie chat non vengono importate: farle esportare prima.
- **Coesistenza** (numero che resta anche nell'app WhatsApp Business): si attiva con l'onboarding dei
  «WhatsApp Business app users» tramite un fornitore (Embedded Signup). I messaggi che il titolare scrive
  dall'app arrivano come webhook `smb_message_echoes`: vanno salvati nella conversazione (idempotenti
  sull'id del messaggio) e conviene far tacere l'automazione per un po' quando il titolare risponde a mano.
  ([Onboard WhatsApp Business app users](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/onboarding-business-app-users))
  Limiti e funzioni disponibili in coesistenza: **da verificare** sulla pagina al momento dell'attivazione.
- Una SIM economica o un fisso che riceve SMS/chiamate va bene per il codice di verifica.

## 6. Versione Graph API

Ultima versione all'1/12/2026: **v27.0** (rilasciata il 4/11/2026); v26.0 del 29/7/2026; v25.0 disponibile
fino al 29/7/2028. ([Changelog](https://developers.facebook.com/docs/graph-api/changelog))
Metti la versione in una variabile di configurazione, non scritta in giro nel codice.

## 7. Limiti di invio e throughput

- **Limite di messaggistica**: numero massimo di **utenti unici** a cui consegni messaggi **fuori dalla
  finestra di assistenza** (quindi template iniziati da te) in 24 h mobili. Livelli: **250 → 2.000 →
  10.000 → 100.000 → illimitato**. Oggi è calcolato **a livello di business portfolio** e condiviso
  da tutti i numeri del portfolio (in passato era per numero: guide vecchie possono dire il contrario).
  - Portfolio nuovo: 250.
  - A 2.000: verifica dell'azienda, oppure 2.000 messaggi consegnati a utenti unici in 30 giorni con
    template di qualità alta.
  - Oltre: automatico se la qualità è buona e negli ultimi 7 giorni hai usato almeno metà del limite.
  ([Messaging limits](https://developers.facebook.com/docs/whatsapp/messaging-limits), aggiornata 21/5/2026)
- Le risposte dentro la finestra di 24 h non consumano questo limite.
- **Throughput**: fino a 80 messaggi/secondo per numero di default; **1 messaggio ogni 6 secondi allo
  stesso utente** (errore `131056` se esageri).
  ([About the platform](https://developers.facebook.com/docs/whatsapp/cloud-api/overview))
- **Consiglio pratico**: invia a piccoli lotti (es. qualche decina al minuto) in una fascia oraria
  decente, ricontrollando il consenso prima di ogni singolo invio.
- Novità da tenere d'occhio: utenti con **username** e ID per azienda (BSUID) — in alcuni webhook il numero
  di telefono può mancare. Non dare per scontato che `wa_id` ci sia sempre.
