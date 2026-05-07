# Rechtliche Hinweise

> ⚠️ **Disclaimer:** Diese Hinweise sind keine Rechtsberatung. Vor Live-Gang: Anwalt für Wettbewerbsrecht konsultieren (z. B. WBS.legal, Härting Rechtsanwälte).

## 1. Google Terms of Service

[Google's Maps User Contributed Content Policy](https://maps.google.com/help/maps/permissions/) verbietet **explizit** bezahlte oder mit Anreizen versehene Bewertungen.

> Konsequenzen bei Verstoß: Löschung aller Bewertungen, Account-Sperre, möglicher Verlust der Google-Business-Profile-Sichtbarkeit.

**Saubere Lösung in unserem Tool:**
- Bewertung wird auf **eigener Plattform** abgegeben (iframe-Tool)
- Gutschrift wird **unabhängig** vom Google-Klick ausgezahlt
- Google-Redirect ist ein **optionaler** zusätzlicher Schritt ohne weitere Belohnung
- Hinweis im Tool: "Wir bezahlen für ehrliches Feedback, nicht für positive Bewertungen"

**Aktuell im Code umgesetzt:** ✓ (Step 4 zeigt Google-Button erst NACH Submit, ohne weitere Belohnung)

---

## 2. UWG (Gesetz gegen den unlauteren Wettbewerb)

### § 5a Abs. 4 UWG — Kennzeichnung kommerzieller Bewertungen

Bewertungen mit wirtschaftlichem Anreiz müssen **als solche gekennzeichnet** werden.

**Pflicht-Texte im Tool:**

✓ Bereits vorhanden:
- "Wir bezahlen Sie für Ihre **ehrliche** Rückmeldung – nicht für eine positive Bewertung"

➕ Noch zu ergänzen:
- Kennzeichnung der Bewertung selbst: Bei Anzeige auf der Website muss markiert werden "Mit Gutschrift incentiviert"

### BGH-Urteil "Echte Bewertungen" (I ZR 193/20, 2021)

Bewertungen müssen authentisch sein. Zulässig sind:
- ✓ Verifikation per Rechnungsnummer (haben wir)
- ✓ Anreiz für ehrliches Feedback (haben wir)

Unzulässig:
- ✗ Anreiz nur bei positiver Bewertung
- ✗ Vorab-Filter ("nur 5-Sterne-Bewertungen freischalten")

---

## 3. DSGVO

### Verarbeitete personenbezogene Daten

| Datum | Kategorie | Rechtsgrundlage |
|-------|-----------|------------------|
| Name | Art. 4 Nr. 1 | Art. 6 (1) b — Vertrag |
| E-Mail | Art. 4 Nr. 1 | Art. 6 (1) b — Vertrag |
| IBAN + Kontoinhaber | Art. 9 (sensitiv) | Art. 6 (1) b — Vertrag |
| Rechnungsnr. | Art. 4 Nr. 1 | Art. 6 (1) b — Vertrag |
| Bewertungstext | Art. 4 Nr. 1 | Art. 6 (1) a — Einwilligung |

### Pflichten

- [ ] **Datenschutzerklärung erweitern** auf der Santen-Website (Tool-Sektion)
- [ ] **AVV** mit Hosting-Anbieter (Vercel, Netlify, Hetzner)
- [ ] **AVV** mit Backend-Service (Make.com, Web3Forms — Templates verfügbar)
- [ ] **Löschkonzept:** IBAN nach Auszahlung löschen (max. 30 Tage)
- [ ] **Verarbeitungsverzeichnis** (Art. 30 DSGVO) updaten

### IBAN-Schutz – kritisch

- ✗ NIEMALS in localStorage speichern
- ✗ NIEMALS im Browser-Log oder Server-Log im Klartext
- ✓ Bei Speicherung: Verschlüsselung (z. B. AES-256)
- ✓ Zugriff nur für Auszahlungsberechtigten (Inhaber)

---

## 4. Steuerliche Aspekte

Die 15 € Gutschrift ist je nach Konstellation:
- **Kein steuerpflichtiges Einkommen für Kunden** (in der Regel <30 € Bagatellgrenze)
- **Betriebsausgabe für Santen** (Marketingkosten) — Buchhaltung darüber informieren
- **Keine Umsatzsteuer** auf die Auszahlung selbst

→ Mit Steuerberater des Kunden abklären, korrekte Verbuchung als "Werbekosten" oder "Gutschrift".

---

## 5. Pflicht-Checkliste vor Live-Gang

- [ ] Datenschutzerklärung Santen-Website angepasst
- [ ] Impressum auf Tool-Seite verlinkt
- [ ] Cookie-Banner berücksichtigt das Tool (falls Cookies)
- [ ] AVV mit Backend-Service unterschrieben
- [ ] IBAN-Verschlüsselung getestet
- [ ] Anwalt-Review der Tool-Texte (~ 200–400 € einmalig)
- [ ] Santen über UWG-Kennzeichnungspflicht informiert (schriftlich)

---

## 6. Empfehlung an ReachFix

**Schreibt einen 1-Pager "Rechtlicher Rahmen Bewertungstool"** und legt das jedem Kunden vor Vertragsunterzeichnung vor. Damit:
- Ihr seid raus aus der Haftung
- Kunde ist informiert und entscheidet bewusst
- Professioneller Eindruck

Wenn ein Kunde sagt "macht trotzdem positive Bewertungen erzwingen" → ablehnen. Reputationsschaden für ReachFix wäre größer als der Auftrag.
