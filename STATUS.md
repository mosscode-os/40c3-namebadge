# STATUS – 40C3_Namebadge (`org.mosscode.namebadge`)

## Aktueller Stand
- Version 1.2.0 (Deutsch und Englisch, Gate-ABI 0.14): Namensschild für den 40C3 „Model Citizens“ (27.–30.12.2026) mit Citizen aus Kopf, Augen, Nase, Mund, Körper (jedes Teil auch „nichts“), „HELLO my name is“ und Name; Editor auf dem Canvas, Name über die OS-Tastatur. Braucht Gate-ABI 0.14 (`CANVAS`, Dateien im Paket, Sprachen). Im Store-Katalog `spores`. Bis 30.11.2026 als Beispiel im SDK (`examples/namebadge`), mit Historie hierher umgezogen.
- Im OS-Simulator geprüft (Demo-Katalog in `mosscode/test/store/namebadge`, Bilder 46–50 in `screenshots/` des Arbeitsordners).

## Offene Aufgaben
- Auf dem echten Panel prüfen (Hardware ab 16.12.2026): Graustufen, Teil-Refresh im Editor (Grau als Punktraster bis zum nächsten Voll-Refresh), Schild im Ruhezustand.

## Entscheidungen
- Teile und Schriften werden vorab gerastert (Teile lauflängenkodiert in 4 Stufen, Schriften als 1-Bit-Bitmaps) und als Assets mitgeliefert: kein SVG- oder TrueType-Renderer in 64 KiB, und die Daten passen nicht in den linearen Speicher. Der Avatar wird in Streifen von 20 Zeilen zusammengesetzt.
- Farben: Hintergrund `#031202` → Schwarz, Hauptfarbe `#75B54B` → Hellgrau, `#DFEED5` → Weiß.
- Positionen der Teile nach dem inoffiziellen Citizen Creator (CC0), damit die Citizens gleich aussehen.
- Eigenes Repo: App-Version = Repo-Version (`app.json`, Tags `vX.Y.Z`).

## Bekannte Probleme
- Keine bekannt.
