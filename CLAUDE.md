# Claude Code Context

Diese Datei gibt Claude Code Kontext über das Projekt. Bitte vor jeder größeren Änderung lesen.

## Projekt-Kontext

**Was:** Bewertungstool mit Gutschriftsystem (15 € für ehrliche Bewertungen)
**Für wen:** Santen Malereibetrieb UG (erster Kunde von ReachFix)
**Wo eingebettet:** Per iframe auf https://santen-malereibetrieb-de.wd4.securewebdemo.net/
**Sprache:** Deutsch (zwingend — Zielgruppe: Handwerkskunden in DE, oft älter)

## Tech-Stack

- **Frontend:** Vanilla HTML/CSS/JS (single file `src/index.html`)
- **Schriften:** Fraunces (display, serif) + Manrope (body, sans)
- **Brand-Farben:** `#4667aa` (Santen-Blau), siehe CSS-Variablen in `:root`
- **Backend:** Noch nicht entschieden — Optionen in `backend/README.md`

## Designprinzipien

- **Vertrauen vor Style:** Kunden sind oft 50+, brauchen klare Buttons & lesbare Schrift
- **Mobil-first:** Mind. 50 % der Kunden öffnen das Tool am Handy
- **Keine "AI-Aesthetics":** Kein Purple, kein Glassmorphism, kein Inter
- **Iframe-tauglich:** Keine festen Höhen, kein `position: fixed` außer für Notwendiges

## Wichtige Regeln

1. **Keine Bewertung gegen Geld** — Gutschrift ist immer für **ehrliche** (auch kritische) Bewertungen. Niemals "5 Sterne = Gutschrift" implementieren.
2. **DSGVO-Pflicht:** IBAN ist personenbezogen → niemals in localStorage, niemals ungeprüft an Drittanbieter
3. **Google TOS:** Google-Redirect darf nicht **belohnt** sein — Gutschrift wird auch ohne Google-Klick ausgezahlt

## Was als Nächstes ansteht

Siehe [`docs/ROADMAP.md`](./docs/ROADMAP.md). Priorität:
1. Backend-Endpoint anbinden (Make.com Webhook empfohlen für MVP)
2. Google Place ID eintragen
3. Admin-Dashboard für Santen (Bewertungen sehen, Status setzen)
4. Datenschutzerklärung & Impressum verlinken

## Coding Style

- Deutsche Variablennamen für UI-Strings, Englisch für Logik
- Tabs vs. Spaces: 2 Spaces
- Keine externen JS-Frameworks im Frontend (Vanilla bleiben)
- Backend: Node.js + Express ODER reines PHP — vor Implementierung mit Martin abklären
