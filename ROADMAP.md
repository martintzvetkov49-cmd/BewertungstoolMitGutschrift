# Roadmap

## Phase 1 · MVP (Diese Woche)

- [x] Frontend-Prototyp gebaut (`src/index.html`)
- [x] Mehrstufiger Flow: Projekt → Bewertung → IBAN → Submit
- [x] Sterne-Rating, Validierung, Google-Redirect
- [ ] **Backend anbinden** → Make.com Webhook (siehe `backend/README.md`)
- [ ] **Google Place ID** für Santen finden und eintragen
- [ ] **Subdomain einrichten** (bewertung.santen-malereibetrieb.de)
- [ ] **Auf GitHub Pages / Vercel deployen**
- [ ] **Datenschutzerklärung** auf Santen-Website ergänzen
- [ ] **Live-Test** mit Test-Rechnungsnummer

## Phase 2 · Härtung (Woche 2)

- [ ] **Spam-Schutz:** Cloudflare Turnstile oder reCAPTCHA v3
- [ ] **Honeypot-Feld** für Bot-Erkennung
- [ ] **Rate-Limiting** im Backend (5 Submissions/IP/h)
- [ ] **IBAN-Validierung** verbessern (Modulo-97-Check, nicht nur Format)
- [ ] **E-Mail-Bestätigung** an den Kunden (Doppel-Opt-In für DSGVO)
- [ ] **Dynamic iframe height** via postMessage

## Phase 3 · Admin-Dashboard (Woche 3–4)

Eigene Mini-App für Santen zum Verwalten der Bewertungen:

- [ ] Login (einfaches Passwort + 2FA)
- [ ] Liste aller Bewertungen mit Filter (pending / paid / rejected)
- [ ] Detail-Ansicht: Rechnungsnummer abgleichen
- [ ] Status-Buttons: "Verifiziert" / "Abgelehnt"
- [ ] SEPA-Export für Sammelüberweisung (.XML / CAMT)
- [ ] Statistik: Bewertungen/Monat, Ø Sterne, Conversion zu Google

## Phase 4 · Multi-Tenant (Skalierung)

Wenn ReachFix mehr Kunden hat:

- [ ] Daten-Schema mit `tenant_id`
- [ ] Tenant-spezifische Branding-Konfiguration (Logo, Farben, Texte)
- [ ] Self-Service-Onboarding für neue Kunden
- [ ] White-Label-Domain pro Kunde
- [ ] Stripe Connect für automatische Auszahlung an Kunden-Konten
- [ ] Gemeinsames Marketing-Asset: "Bewertungstool von ReachFix"

## Phase 5 · Erweiterte Features (Optional)

- [ ] **Multi-Language** (DE/EN/FR/IT)
- [ ] **WhatsApp-Integration:** Bewertungslink per WhatsApp Business API verschicken
- [ ] **QR-Code-Generator** für Rechnungen / Visitenkarten
- [ ] **Trustpilot/ProvenExpert-Sync** statt nur Google
- [ ] **NPS-Score** zusätzlich zur Sterne-Bewertung
- [ ] **Foto-Upload** ("Vorher/Nachher" für höhere Bewertungs-Qualität)

---

## Tech-Debt / Known Issues

- [ ] Schriften werden von Google CDN geladen → DSGVO-Grauzone, lokal hosten
- [ ] Single HTML File → bei Wachstum auf Vite/Astro umsteigen
- [ ] Keine Tests → vor Phase 3 Playwright-Tests einbauen

---

## Erste Aufgabe für Claude Code

**Nimm dir das hier vor, wenn du in Claude Code öffnest:**

```
Ich möchte das Backend per Make.com Webhook anbinden.
Schritte:
1. In src/index.html die submitForm() Funktion so umbauen, dass sie an
   process.env.WEBHOOK_URL POSTet (oder Konfig aus config.js)
2. Eine config.js anlegen für GOOGLE_REVIEW_URL und WEBHOOK_URL
3. Loading-State während Submit verbessern (aktuell nur Text-Wechsel)
4. Error-Handling für Network-Fehler einbauen
5. README.md updaten
```
