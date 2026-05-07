# Integration auf der Kunden-Website

## Standardfall: iframe-Embed

Empfohlen für die meisten Fälle — funktioniert mit jedem CMS.

```html
<iframe
  src="https://bewertung.santen-malereibetrieb.de/"
  style="width: 100%; min-height: 1100px; border: 0; display: block;"
  loading="lazy"
  title="Bewertung abgeben"
  allow="clipboard-write">
</iframe>
```

**Wichtig:**
- `allow="clipboard-write"` ist nötig, damit der Bewertungstext für Google kopiert werden kann
- `min-height: 1100px` reicht für Step 1 — siehe unten für dynamische Höhe

## Dynamische Höhe (optional)

Damit der iframe sich an den Inhalt anpasst, muss postMessage zwischen Tool und Parent-Page laufen.

**Im Tool (`src/index.html`), am Ende von `goToStep()`:**

```javascript
window.parent.postMessage({
  type: 'reachfix-resize',
  height: document.body.scrollHeight
}, '*');
```

**Auf der Parent-Page:**

```html
<iframe id="reachfix-tool" src="..." style="width:100%;border:0;"></iframe>
<script>
  window.addEventListener('message', (e) => {
    if (e.data?.type === 'reachfix-resize') {
      document.getElementById('reachfix-tool').style.height = e.data.height + 'px';
    }
  });
</script>
```

---

## Wo auf der Santen-Website?

Empfehlung: **Eigene Unterseite** `/bewertung` mit Menüpunkt "Bewertung abgeben"

```
Santen-Website
├── Startseite
├── Unser Malerbetrieb
├── Leistungen
├── Referenzen
├── Bewertung abgeben  ← NEU (iframe-Embed hier)
├── Jobs
└── Kontakt
```

**Alternative:** Link in der Rechnung (`Bewerten Sie uns und erhalten Sie 15 € → bewertung.santen-malereibetrieb.de`)

---

## DNS-Setup

Subdomain einrichten (bei IONOS, Strato, o. ä.):

```
Typ   Name        Wert
CNAME bewertung   <hosting-target>
```

Hosting-Targets:
- **GitHub Pages:** `<username>.github.io`
- **Vercel:** `cname.vercel-dns.com`
- **Netlify:** `<site>.netlify.app`

---

## CORS-Header (falls Backend separat)

Wenn Frontend auf `bewertung.santen-malereibetrieb.de` und Backend auf `api.reachfix.at` läuft:

```
Access-Control-Allow-Origin: https://bewertung.santen-malereibetrieb.de
Access-Control-Allow-Methods: POST, OPTIONS
Access-Control-Allow-Headers: Content-Type
```

---

## Performance-Hinweise

- Tool lädt ~2 externe Schriften (Fraunces, Manrope) — ca. 80 KB
- Kein JS-Framework, kein Build-Step nötig
- Lighthouse-Score: 95+ Performance erwartbar

Bei Bedarf können die Schriften lokal gehostet werden (siehe Google Webfonts Helper).
