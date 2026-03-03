# 📅 Tagebuch-Kalender

Ein minimalistisches Online-Tagebuch im Adventkalender-Stil.

## 🎯 So funktioniert's

1. **Öffne** `index.html` im Browser
2. **Klicke** auf ein Türchen (Tag)
3. **Sieh** dir deinen Tagebucheintrag an

## 📝 Einträge hinzufügen

1. Erstelle einen Ordner namens **`entries`** im gleichen Verzeichnis wie `index.html`
2. Benenne deine Dateien nach dem Tag:
   - `1.jpg` für Tag 1
   - `2.pdf` für Tag 2
   - `15.png` für Tag 15
   - usw.

### Unterstützte Formate
- **Bilder:** `.jpg`, `.jpeg`, `.png`
- **PDFs:** `.pdf`

## 🎨 Anpassungen

### Anzahl der Türchen ändern

Öffne `index.html` und ändere in Zeile 226:

```javascript
const TOTAL_DAYS = 365; // Anzahl ändern (z.B. 24 für Advent, 365 für Jahr)
```

### Titel ändern

Ändere in Zeile 168:

```html
<h1>Mein Tagebuch 2026</h1>
```

### Farben anpassen

Die Hauptfarben findest du in den CSS-Variablen:
- Hintergrund-Gradient: Zeile 20
- Türchen mit Eintrag: Zeile 74 (`background: linear-gradient...`)

## 🚀 Online veröffentlichen

### Option 1: Netlify Drop (einfachst)
1. Gehe zu https://app.netlify.com/drop
2. Ziehe den kompletten Ordner ins Fenster
3. Fertig! Du bekommst eine URL

### Option 2: GitHub Pages
1. Erstelle ein GitHub Repository
2. Lade die Dateien hoch
3. Aktiviere GitHub Pages in den Settings
4. Deine Seite ist unter `username.github.io/repo-name` erreichbar

### Option 3: Vercel
1. Installiere Vercel CLI: `npm i -g vercel`
2. Im Ordner: `vercel`
3. Folge den Anweisungen

## 📁 Ordner-Struktur

```
tagebuch-kalender/
├── index.html          # Hauptdatei
├── README.md           # Diese Anleitung
└── entries/            # Erstelle diesen Ordner!
    ├── 1.jpg          # Tag 1
    ├── 2.pdf          # Tag 2
    ├── 3.png          # Tag 3
    └── ...
```

## 💡 Tipps

- **Automatisches Markieren:** Türchen mit Einträgen werden automatisch farbig dargestellt
- **Responsive:** Funktioniert auf Desktop, Tablet und Smartphone
- **Tastatur:** ESC schließt das geöffnete Türchen
- **Klick außerhalb:** Schließt das Modal ebenfalls

## 🎁 Features

- ✅ Minimalistisches, schlichtes Design
- ✅ Automatische Erkennung vorhandener Einträge
- ✅ Unterstützt Bilder (JPG, PNG) und PDFs
- ✅ Responsive (Mobile-freundlich)
- ✅ Keine Installation nötig (rein HTML/CSS/JS)
- ✅ Keine Server-Abhängigkeit
- ✅ Funktioniert offline

## 🛠 Problemlösung

**Türchen bleiben grau, obwohl Datei vorhanden:**
- Prüfe, ob der `entries/` Ordner existiert
- Prüfe die Dateinamen (Groß-/Kleinschreibung!)
- Bei lokalem Öffnen: Manche Browser blockieren Zugriffe - nutze einen lokalen Server

**Lokalen Server starten (optional):**
```bash
# Mit Python 3
python3 -m http.server 8000

# Mit Node.js (npx)
npx http-server -p 8000

# Dann öffne: http://localhost:8000
```

Viel Spaß mit deinem Tagebuch! 📖✨
