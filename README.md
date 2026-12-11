# BlutLabor – Blut und Blutkreislauf

WP BICH · Klasse 10 · Win

Statische Web-App: eine HTML-Datei, kein Build-Schritt. Läuft auf iPad, Smartphone und PC, lässt sich als App auf dem Home-Bildschirm ablegen und funktioniert nach dem ersten Aufruf auch offline (nur die Film-Links brauchen Internet).

## Inhalt des Ordners

| Datei | Zweck |
|---|---|
| `index.html` | Die komplette Lerneinheit |
| `manifest.webmanifest` | App-Name, Farbe, Symbole |
| `sw.js` | Service Worker für die Offline-Nutzung |
| `icons/` | App-Symbole |
| `vercel.json` | Einstellungen für Vercel |
| `package.json` | nur für den Weg über das Terminal |

## Ablauf: BlutLabor auf Vercel hochladen

### Weg A – Vercel Drop (am schnellsten, ohne GitHub)
1. Die ZIP-Datei `blutlabor-vercel.zip` entpacken. Es entsteht der Ordner `blutlabor-app`.
2. Im Browser **vercel.com/drop** öffnen und mit dem Vercel-Konto anmelden.
3. Den **Ordner** `blutlabor-app` (oder die ZIP-Datei) auf die Seite ziehen.
4. Team auswählen, als Projektname z. B. `blutlabor` eintragen, **Deploy** wählen.
5. Nach etwa einer Minute erscheint die Adresse, z. B. `https://blutlabor.vercel.app`. Öffnen und testen.

Hinweis: Mit Vercel Drop entsteht bei jedem neuen Hochladen ein neues Projekt mit neuer Adresse. Für spätere Änderungen daher besser Weg B nutzen.

### Weg B – über GitHub (empfohlen, wenn die Einheit noch geändert wird)
1. Auf **github.com** anmelden → **New repository** → Name `blutlabor` → **Create repository**.
2. **uploading an existing file** wählen und **alle Dateien und den Ordner `icons`** aus `blutlabor-app` hineinziehen → **Commit changes**.
3. Auf **vercel.com** → **Add New… → Project** → GitHub verbinden → Repository `blutlabor` → **Import**.
4. Framework Preset: **Other**. Build Command und Output Directory leer lassen → **Deploy**.
5. Später: neue `index.html` auf GitHub hochladen (gleicher Name) → Vercel veröffentlicht automatisch unter derselben Adresse.

### Weg C – per Terminal (mit Node.js)
```bash
cd blutlabor-app
npx vercel          # Vorschau
npx vercel --prod   # endgültige Version
```

### Eigene Adresse
Im Vercel-Projekt unter **Settings → Domains** lässt sich die Adresse ändern, z. B. `blutlabor-win.vercel.app`, falls `blutlabor` schon vergeben ist.

## Nach dem Hochladen prüfen
- [ ] Seite öffnet sich, Anmeldung mit Klasse und Vornamen klappt.
- [ ] Freischalt-Code (z. B. ROT27) öffnet Station 2.
- [ ] In der Auswertung lädt „Abgabe-Datei speichern (PDF)“ eine PDF herunter.
- [ ] Die PDF lässt sich in der „BlutLabor – Lehrkraft-Auswertung“ einlesen.
- [ ] Auf dem iPad: Teilen → **Zum Home-Bildschirm** → App-Symbol erscheint.

## Gut zu wissen
- Die Schülerantworten werden nur im Browser des jeweiligen Geräts gespeichert (localStorage), nicht auf einem Server. Abgabe weiterhin über die PDF in Nextcloud „Rückgabe“.
- Die Vercel-Adresse ist eine andere Website als claude.ai: Was ein Schüler auf claude.ai bearbeitet hat, erscheint nicht in der Vercel-Version und umgekehrt. Am besten nur eine Version an die Klasse geben.
- Die Lehrkraft-Auswertung bleibt privat auf claude.ai und wird **nicht** hochgeladen.
- Nach einem Update lädt die App beim nächsten Öffnen mit Internet die neue Version. Bei Änderungen an `sw.js` den Namen `blutlabor-v1` hochzählen (`blutlabor-v2` …).
- Die Freischalt-Codes stehen im Quelltext. Für den Unterricht reicht das, eine echte Sperre ist es nicht.
