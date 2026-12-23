# Tilgungsrechner

Rechner für zwei Hauskredite (Schwäbisch Hall und Genobank) als einfache Web-App.

- `index.html` – Tilgung kompakt: Restschuld heute, Sondertilgung je Jahr, „Was wäre wenn“ und Empfehlung
- `tilgungsrechner.html` – ausführlicher Rechner mit Szenario-Vergleich, Diagramm und Tilgungsplan

Beide Seiten laufen komplett im Browser, ohne Server. Eingaben werden nur im Browser des jeweiligen Geräts gespeichert (localStorage), nicht im Repository.

## Online nutzen (GitHub Pages)

1. Im Repository: **Settings → Pages**
2. Unter „Build and deployment“: Source **Deploy from a branch**, Branch wählen, Ordner **/ (root)**, **Save**
3. Nach 1–2 Minuten ist die App erreichbar unter `https://<benutzername>.github.io/<repository>/`

Hinweis: GitHub Pages für private Repositories gibt es nur mit einem kostenpflichtigen GitHub-Plan. Mit kostenlosem Konto muss das Repository öffentlich sein. Im Code stehen nur Beispielwerte, keine persönlichen Daten.

Auf dem Handy die Seite öffnen und „Zum Home-Bildschirm“ wählen – dann startet sie wie eine App.

Alle Werte sind eine Schätzung und können von der Bankabrechnung abweichen.
