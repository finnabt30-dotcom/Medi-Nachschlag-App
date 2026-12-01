# RTW-Nachschlag als App installieren (GitHub Pages)

## Einmalig einrichten (ca. 5 Minuten, am Rechner einfacher)
1. Auf github.com anmelden (kostenloses Konto genügt) und oben rechts **+ → New repository** wählen.
2. Name z. B. `rtw-nachschlag`, **Public** wählen, **Create repository**.
   (Public heißt: Die Seite ist per Link erreichbar. Sie enthält nur deine Medikamentendaten aus dem Startstand,
   keine Patientendaten. Trage nichts Vertrauliches ein, das nicht öffentlich sein darf.)
3. Im neuen Repo **uploading an existing file** wählen und **alle Dateien aus diesem Ordner** hineinziehen
   (index.html, sw.js, manifest.webmanifest, alle .png). Dann **Commit changes**.
4. **Settings → Pages**. Unter „Build and deployment“: Source = *Deploy from a branch*, Branch = `main`, Ordner `/ (root)`, **Save**.
5. Nach 1–2 Minuten steht oben die Adresse: `https://DEIN-NAME.github.io/rtw-nachschlag/`

## Auf dem Handy installieren
- **Android (Chrome):** Adresse öffnen, einmal komplett laden lassen, dann Menü (⋮) → **App installieren**
  (oder „Zum Startbildschirm hinzufügen“).
- **iPhone (Safari):** Adresse öffnen → Teilen-Symbol → **Zum Home-Bildschirm**.
- Danach einmal die App öffnen, solange du Netz hast. Ab dann funktioniert sie auch im Funkloch.
  Flugmodus-Test vor dem ersten Einsatz machen.

## Wichtig
- Die Daten (Änderungen, Quellen, „geprüft“-Haken) liegen **nur auf dem jeweiligen Gerät**.
  Über Menü **Daten → Exportieren / Importieren** bekommst du denselben Stand auf mehrere Geräte.
- Browser-Daten löschen = Änderungen weg. Vorher exportieren.
- **Neue Fassung der App einspielen:** Datei im Repo ersetzen und in `sw.js` die Versionsnummer erhöhen
  (`rtw-nachschlag-v3` → `v4`). Beim nächsten Öffnen mit Netz holt sich das Gerät die neue Fassung.
- Prüfe vor dem Einsatz alle Einträge gegen eure SOP (alle Startdaten sind „UNGEPRÜFT“).

## Daten (SAA/BPR 2025) importieren
1. Die Datei `rtw-nachschlag-saa-bpr-2025.json` aufs Handy laden (z. B. in „Downloads“).
2. In der App oben rechts **⋯ Daten → Importieren (JSON-Datei)** und die Datei auswählen, mit „OK“ bestätigen.
   Der Import ersetzt alle bisherigen Einträge. Wer eigene Änderungen hat, exportiert vorher.
3. Alle Einträge stehen zunächst auf „UNGEPRÜFT“. Nach dem Abgleich mit dem Original im Eintrag
   auf **Als geprüft markieren** tippen.

## Schreibweise in den Textfeldern (Bearbeiten)
- `• ` (Punkt + Leerzeichen) am Zeilenanfang = Spiegelstrich, eine Zeile pro Punkt
- `## ` am Zeilenanfang = Zwischenüberschrift
- `→ ` am Zeilenanfang = eingerückte Folgezeile
