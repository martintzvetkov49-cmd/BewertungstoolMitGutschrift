# Backend-Optionen

Der Frontend-Submit ist aktuell simuliert (`src/index.html`, Funktion `submitForm()`). Hier sind die Backend-Optionen sortiert nach Aufwand.

## Was das Backend können muss

1. **Empfangen:** POST mit Bewertungsdaten + IBAN
2. **Speichern:** Bewertung mit Status "ausstehend"
3. **Benachrichtigen:** E-Mail an Santen (info@santen-malereibetrieb.de)
4. **Validieren:** Rate-Limiting, Spam-Schutz, IBAN-Check
5. **Verwalten:** Admin-Ansicht zum Status ändern (geprüft / ausgezahlt / abgelehnt)

---

## Option A: Make.com Webhook (Empfohlen für MVP)

**Zeit bis Live:** ~30 Min
**Kosten:** 0 € (1.000 Operations/Monat gratis)

### Setup

1. Make.com Account anlegen → neues Scenario
2. Trigger: `Webhooks → Custom webhook` → URL kopieren
3. Aktion 1: `Email → Send email` → an info@santen-malereibetrieb.de
4. Aktion 2: `Google Sheets → Add row` → Bewertungen-Spreadsheet
5. Webhook-URL in `src/index.html` eintragen:

```javascript
await fetch('https://hook.eu2.make.com/DEINE_WEBHOOK_ID', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify(state.data)
});
```

**Vorteil:** Kein Server, kein Code, einfach erweiterbar (z. B. Slack-Notification, automatischer SEPA-Eintrag)

**Nachteil:** Datenverarbeitung außerhalb DE → AVV mit Make.com nötig (gibt's standardmäßig)

---

## Option B: Web3Forms (Nur E-Mail)

**Zeit bis Live:** ~10 Min
**Kosten:** 0 € (250 Submissions/Monat gratis)

```javascript
await fetch('https://api.web3forms.com/submit', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({
    access_key: 'DEIN_ACCESS_KEY',
    ...state.data
  })
});
```

**Vorteil:** Sehr schnell, DSGVO-konform (EU-Server)
**Nachteil:** Nur E-Mail, keine Datenbank, keine Admin-Ansicht

---

## Option C: Eigenes Node.js Backend

**Zeit bis Live:** ~1–2 Tage
**Kosten:** ~5 €/Monat (Hetzner Cloud o. ä.)

### Stack-Empfehlung

- **Runtime:** Node.js 20+ mit Express
- **Datenbank:** SQLite (für 1 Kunde reicht das) oder PostgreSQL
- **Hosting:** Hetzner Cloud + Caddy (auto-HTTPS) oder Railway/Fly.io
- **E-Mail:** Resend.com oder SMTP via Mailgun

### Endpunkte

```
POST /api/reviews          → Neue Bewertung empfangen
GET  /api/admin/reviews    → Liste (mit Auth)
PUT  /api/admin/reviews/:id → Status ändern
```

### Schema

```sql
CREATE TABLE reviews (
  id INTEGER PRIMARY KEY,
  invoice_number TEXT NOT NULL,
  customer_name TEXT NOT NULL,
  email TEXT NOT NULL,
  project_description TEXT,
  rating INTEGER NOT NULL,
  review_text TEXT NOT NULL,
  iban TEXT NOT NULL,
  account_holder TEXT NOT NULL,
  status TEXT DEFAULT 'pending', -- pending | verified | paid | rejected
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  paid_at TIMESTAMP
);
```

**Vorteil:** Volle Kontrolle, Admin-Dashboard möglich, skalierbar auf weitere Kunden
**Nachteil:** Mehr Aufwand, Server-Wartung

---

## Empfehlung

**Für Santen (1. Kunde):** Option A (Make.com) — schnell live, ausreichend
**Wenn ReachFix wächst (3+ Kunden):** Option C — eigene SaaS-Plattform mit Multi-Tenant

---

## Sicherheit – Pflicht für alle Optionen

- [ ] Rate-Limiting (max. 5 Submissions/IP/Stunde)
- [ ] Honeypot-Feld gegen Bots
- [ ] reCAPTCHA v3 ODER Cloudflare Turnstile
- [ ] CORS auf Santen-Domain beschränken
- [ ] IBAN niemals im Klartext loggen
- [ ] HTTPS-only (HSTS-Header)
