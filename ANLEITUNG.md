# 📖 Journal - Monatliches Tagebuch

Ein schlichtes, minimalistisches Online-Journal das den aktuellen Monat als Kalender anzeigt.

## 🚀 Schnellstart

1. **Öffne** `journal.html` im Browser
2. Du siehst automatisch den **aktuellen Monat** (z.B. März 2026)
3. **Klicke** auf einen Tag, um deinen Eintrag zu sehen
4. **Navigation:** Vor/Zurück durch die Monate oder "Heute"-Button

## 📝 Einträge hinzufügen

Lege deine Dateien im **`entries/`** Ordner ab. Benenne sie nach einem dieser Formate:

### Option 1: Mit vollständigem Datum (empfohlen)
```
2026-03-15.jpg    → 15. März 2026
2026-04-01.pdf    → 1. April 2026
2026-12-24.png    → 24. Dezember 2026
```

### Option 2: Nur Tag (funktioniert für den aktuellen Monat)
```
15.jpg    → Tag 15 des aktuellen Monats
01.pdf    → Tag 1 des aktuellen Monats
```

### Unterstützte Formate
- Bilder: `.jpg`, `.jpeg`, `.png`
- PDFs: `.pdf`

## ✨ Features

- ✅ **Automatischer Monat:** Zeigt immer den aktuellen Monat
- ✅ **Navigation:** Blättere durch alle Monate vor/zurück
- ✅ **Heute-Markierung:** Aktueller Tag wird hervorgehoben (goldener Rahmen)
- ✅ **Farbige Türchen:** Tage mit Einträgen werden lila/violett
- ✅ **Responsive:** Funktioniert auf Handy, Tablet, Desktop
- ✅ **Offline:** Keine Internetverbindung nötig

## 🎨 Design

- Schlichtes, cleanes Design
- Weicher Gradient-Hintergrund
- Lila Farbschema für Einträge
- Minimalistisch und übersichtlich

## 💡 Beispiele

Wenn heute der **15. März 2026** ist:

1. Erstelle eine Datei: `entries/2026-03-15.jpg`
2. Öffne `journal.html`
3. Der Tag 15 ist jetzt lila/farbig
4. Klicke drauf → dein Brief/Foto erscheint

## 🌐 Online veröffentlichen

### Schnellste Methode: Netlify Drop
1. Gehe zu https://app.netlify.com/drop
2. Ziehe den gesamten Ordner ins Fenster
3. Fertig! Du bekommst eine kostenlose URL

### Alternative: GitHub Pages
1. Erstelle ein GitHub-Repository
2. Lade alle Dateien hoch
3. Aktiviere GitHub Pages in Settings
4. Zugriff via `username.github.io/repo-name`

## 🛠 Lokalen Server starten (optional)

Für beste Ergebnisse beim lokalen Testen:

```bash
# Mit Python 3
cd tagebuch-kalender
python3 -m http.server 8000

# Dann öffne: http://localhost:8000/journal.html
```

## 📁 Ordner-Struktur

```
tagebuch-kalender/
├── journal.html           # ← Diese Datei öffnen!
├── ANLEITUNG.md          # Diese Datei
└── entries/              # Deine Einträge hier rein
    ├── 2026-03-01.jpg
    ├── 2026-03-02.pdf
    ├── 2026-03-15.jpg
    └── ...
```

## 🎯 Tipps

- **Heute hervorgehoben:** Der aktuelle Tag hat einen goldenen Rahmen
- **Mehrere Monate:** Nutze vollständige Datums-Namen (2026-03-15.jpg), dann funktioniert Navigation durch alle Monate
- **Nur aktueller Monat:** Nutze einfache Namen (15.jpg), wenn du nur den laufenden Monat verwendest
- **Tastatur:** ESC schließt geöffnete Einträge
- **Klick außen:** Schließt das Modal auch

Viel Freude mit deinem Journal! ✍️
