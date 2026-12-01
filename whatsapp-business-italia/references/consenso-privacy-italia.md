# Consenso e privacy in Italia

> **Non è consulenza legale.** Questa è una guida pratica per sviluppatori e titolari, aggiornata
> all'1/12/2026. Per i casi concreti (informativa, registro, contestazioni) sentire un avvocato o il DPO.

Due regole valgono **insieme** e non si sostituiscono:
1. la **legge** (GDPR + Codice privacy italiano + Garante);
2. le **regole di Meta** (policy WhatsApp Business): anche se la legge lo permettesse, Meta chiede l'opt-in.

## 1. Le norme che contano

| Norma | Cosa dice, in breve | Fonte |
|---|---|---|
| GDPR art. 6 | Serve una base giuridica: consenso (6.1.a), contratto (6.1.b), legittimo interesse (6.1.f)… | [EUR-Lex 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj) |
| GDPR art. 7 | Il consenso va **dimostrato**; si revoca facilmente come si dà; non va legato al servizio se non serve. | idem |
| GDPR art. 13 | Informativa al momento della raccolta (chi, perché, per quanto, diritti). | idem |
| GDPR art. 21 | **Diritto di opposizione** al marketing diretto: in ogni momento, e dopo l'opposizione i dati non si usano più per quello scopo. | idem |
| Codice privacy (D.Lgs. 196/2003) **art. 130**, commi 1–2 | Comunicazioni promozionali con sistemi automatizzati e comunicazioni elettroniche (email, SMS, MMS «o di altro tipo») solo con **consenso preventivo** (opt-in). | [Art. 130 (testo)](https://www.brocardi.it/codice-della-privacy/parte-ii/titolo-x/capo-i/art130.html) |
| Art. 130, comma 4 («soft spam») | Senza consenso solo per **coordinate di posta elettronica** date nel contesto di una vendita, per prodotti/servizi **analoghi**, se l'interessato informato non si oppone. | idem |
| Garante, Linee guida spam (2013) | Per messaggi promozionali su WhatsApp, Messenger, social serve lo **specifico consenso** del destinatario. Il passaparola personale tra amici è fuori. | [Comunicato Garante](https://www.garanteprivacy.it/home/docweb/-/docweb-display/docweb/2549317) |
| Garante, provv. 13/3/2025 [10120366] | Messaggi promozionali via WhatsApp senza consenso = trattamento illecito: serve consenso «libero, specifico, inequivocabile ed informato» (art. 130 c. 1–2). | [Provvedimento](https://www.garanteprivacy.it/home/docweb/-/docweb-display/docweb/10120366) |

**Soft spam e WhatsApp**: il comma 4 parla di **posta elettronica**. Non abbiamo trovato una fonte
ufficiale che lo estenda al numero di telefono su WhatsApp → **da verificare con un legale**; nel dubbio
trattalo come non applicabile e chiedi il consenso.

## 2. Le regole di Meta sull'opt-in

Dalla pagina [Get opt-in for WhatsApp](https://developers.facebook.com/docs/whatsapp/overview/getting-opt-in)
(aggiornata 16/6/2026):
- l'opt-in deve dire chiaramente che la persona accetta messaggi **da quella attività** (nome
  dell'attività scritto) **su WhatsApp**;
- si può raccogliere su sito, SMS, IVR telefonico, **di persona o su carta**, o in una chat WhatsApp;
- vanno date istruzioni chiare per **disiscriversi** e vanno rispettate;
- consigliato un opt-in **per categoria** (promemoria separati dalle offerte);
- l'attività resta responsabile del rispetto della legge locale.

## 3. «Posso scrivere ai vecchi clienti?»

Risposta corta: **per le promo no, se non hai un consenso specifico al marketing su WhatsApp** (o almeno
via comunicazioni elettroniche, con informativa che lo diceva). Avere il numero in rubrica non basta;
che il cliente abbia comprato in passato non basta.

| Situazione | Promo marketing su WhatsApp | Promemoria/conferme (utility) |
|---|---|---|
| Ha firmato un modulo che cita WhatsApp/offerte con il nome dell'attività | Sì | Sì |
| Ha prenotato un appuntamento e lasciato il numero per i promemoria | **No** (consenso diverso) | Sì, legato al servizio chiesto (base contratto) + opt-in Meta |
| Numero in rubrica da anni, mai chiesto nulla | **No** | Solo se c'è un servizio in corso che lo giustifica |
| Ti ha scritto lui su WhatsApp oggi | Rispondi alla sua domanda (service); la promo è un'altra cosa | Sì |
| Ha scritto STOP | **Mai più**, finché non torna lui a iscriversi | Valuta caso per caso; nel dubbio no |

**Come recuperare i vecchi clienti senza rischi**:
- **QR al banco / in vetrina** che apre WhatsApp con un messaggio già scritto («SÌ, voglio ricevere le
  offerte di …»): è il cliente a scrivere per primo, il consenso è suo, data e ora sono nel messaggio.
- Modulo cartaceo o online con casella **non pre-spuntata** per «offerte su WhatsApp».
- Chiederlo a voce in negozio e annotarlo (chi, quando, chi l'ha raccolto): prova più debole.
- **Mandare un primo messaggio per chiedere il consenso** a chi non l'ha dato: secondo l'orientamento del
  Garante anche la sola richiesta di consenso inviata in modo automatizzato può essere considerata
  comunicazione promozionale non sollecitata → **sconsigliato; da verificare con un legale**.

## 4. Cosa deve fare il software

- **Consenso per canale** (WhatsApp, email, SMS) e per finalità (servizio vs marketing).
- **Registro dei consensi** esportabile: chi, quando, come (modulo, QR, messaggio «SÌ» con id del
  messaggio), testo dell'informativa mostrata.
- **STOP immediato**: parole come «stop», «basta», «cancellami», il pulsante «Stop promozioni», e
  l'errore Meta `131050` (l'utente ha bloccato il marketing) tolgono subito il cliente dal marketing.
  Lo STOP non si annulla dal pannello del titolare: torna solo se è il cliente a riscrivere «SÌ».
- **Ricontrollo del consenso prima di ogni singolo invio**, non solo quando si crea la campagna.
- Footer del modello marketing con l'istruzione per uscire (es. «Rispondi STOP per non ricevere più promo»).
- Conserva il minimo: non salvare testi delle chat nei log tecnici; maschera i numeri nei log (`39***1234`).
- Se usi un fornitore (software, IA), serve un accordo di **responsabile del trattamento** (art. 28 GDPR).
- Se rispondi con un'IA, dillo al cliente (trasparenza): obblighi specifici dell'AI Act per i chatbot
  — **da verificare** la data di applicazione e i dettagli per il tuo caso.

## 5. Telemarketing e Registro delle opposizioni

Il **Registro Pubblico delle Opposizioni** riguarda le **telefonate** (art. 130 c. 3-bis), non i messaggi
WhatsApp: non è una scorciatoia per scrivere senza consenso.
