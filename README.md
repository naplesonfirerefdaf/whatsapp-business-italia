# whatsapp-business-italia — Agent Skill

**IT** — Una Agent Skill (formato Claude / Agent Skills) per chi integra la **WhatsApp Business Platform
(Cloud API di Meta)** per attività italiane: barbieri, ristoranti, negozi, studi, palestre.
Copre setup e go-live con un numero vero, costi in euro per l'Italia, consenso e privacy italiana
(GDPR, art. 130 Codice privacy, Garante), modelli di messaggio, webhook sicuri ed errori comuni con la
soluzione.

Nasce da integrazioni reali, e ogni numero è stato ricontrollato sulla documentazione ufficiale Meta
all'1/12/2026 (link dentro i file). Quello che una fonte non conferma è segnato **«da verificare»**.
Le parti sulla privacy **non sono consulenza legale**.

**EN** — An Agent Skill for developers integrating the **WhatsApp Business Platform (Meta Cloud API)**
for Italian small businesses: setup and go-live, Italian per-message pricing in EUR, Italian consent and
privacy rules, template writing, secure webhooks and a symptom → cause → fix error table. Content is in
Italian. Facts were checked against Meta's official docs on 2026-12-01; unverified points are flagged
«da verificare». Not legal advice.

## Struttura

```
whatsapp-business-italia/
├── SKILL.md                         quando usarla, flusso decisionale, checklist go-live
└── references/
    ├── setup-meta.md                portfolio, app, token System User, subscribed_apps, coesistenza, limiti
    ├── costi-italia.md              tariffe Italia dal 1/10/2026 e conti pronti
    ├── consenso-privacy-italia.md   GDPR, art. 130, Garante, opt-in Meta, vecchi clienti, STOP
    ├── modelli-messaggio.md         limiti, motivi di rifiuto, esempi in italiano, «Leggi altro»
    ├── errori-comuni.md             sintomo → causa → soluzione, codici Meta
    └── webhook-sicurezza.md         verifica, firma HMAC, idempotenza, retry, finestra 24 h
```

## Installazione

Copia la cartella `whatsapp-business-italia/` in `~/.claude/skills/` (Claude Code) oppure caricala
come skill nel tuo ambiente compatibile con Agent Skills.

## Aggiornamenti

Meta cambia i prezzi il 1° gennaio, aprile, luglio e ottobre. Prima di usare le cifre per un preventivo,
ricontrolla il listino EUR alla pagina ufficiale dei prezzi.

---

Fatto da **Atlasware** — [atlasware.it](https://atlasware.it). Licenza MIT.
