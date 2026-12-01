# Rahels Fahrschule

Website für Rahels Fahrschule in Gelterkinden BL. Fahrstunden Kategorie B und Verkehrskundeunterricht.

## Aufbau

Statisches HTML, kein Framework, keine Abhängigkeiten, kein Build-Schritt.

- `CLAUDE.md` – zuerst lesen: Regeln, Entscheide, Wünsche von Rahel
- `index.html` – die ganze Seite, CSS und Skript liegen inline im Dokument
- `BUCHUNG.md` – Online-Buchung mit Cal.com und Apple-Kalender einrichten
- `LOGBUCH.md` – was wann geändert wurde
- `impressum.html`, `datenschutz.html` – Rechtsseiten, teilen sich `assets/seite.css`
- `assets/fonts/` – Switzer und Kaushan Script, lokal eingebunden
- `favicon.svg` – das L-Schild

Keine Cookies, keine Analyse-Werkzeuge, keine Aufrufe an fremde Server.

## Lokal ansehen

```bash
python3 -m http.server 8742
```

Dann http://localhost:8742 öffnen.

## Termin buchen

Rahel bucht über Cal.com, angeschlossen an ihren Apple-Kalender, damit keine Doppeltermine entstehen. Anleitung in `BUCHUNG.md`. Solange `var CAL` in `index.html` leer ist, steht ein Hinweis da und die Anfrage per WhatsApp oder Mail ist offen. Das Formular schickt nichts an einen Server, es öffnet WhatsApp oder das Mailprogramm mit einer fertigen Nachricht.

## Vor dem Livegang

Die Seite ist bewusst aus der Suche genommen, solange sie nicht freigegeben ist.

1. In `index.html`, `impressum.html` und `datenschutz.html` die Zeile `<meta name="robots" content="noindex, nofollow">` entfernen
2. `robots.txt` durch die auskommentierte Freigabe am Dateiende ersetzen
3. `sitemap.xml` anlegen und in `robots.txt` verweisen
4. Kanonische Adresse und `og:url` in `index.html` eintragen

## Offen

- **Preise.** Fahrlektion, Mehrfachabo und VKU stehen als sichtbare Lücke auf der Seite. Sobald die Zahlen bestätigt sind, kommen sie in den Abschnitt `#preise`.
- **Fotos.** Adrian fotografiert am 20.12.2026. Bis dahin ist das Fahrschulauto der Platzhalter im Hero. Gewünscht: Rahel mit dem Auto, bei Tageslicht, kein Text im Bild, keine KI-Bilder.
- **Buchung.** Cal.com-Konto einrichten (`BUCHUNG.md`), Entscheid Bestätigung ja oder nein von Rahel.
- **Lokal-Links.** Die Verkehrsschule-Seite braucht IDs `lokal-gelterkinden`, `lokal-liestal`, `lokal-oberdorf` an den Lokal-Karten, damit die Links direkt zur Terminauswahl springen.
- **Impressum.** Postadresse, allfällige UID und Rechtsform fehlen, bis entschieden ist, was davon öffentlich stehen soll.
- **Datenschutz.** Der Hosting-Anbieter ist im Text noch nicht benannt.
- **Logo.** Rahel liefert es noch. Bis dahin: Lenkrad, Wortmarke und Schreibschrift sind aus den Fotos der Autobeschriftung nachgebaut, das Lenkrad als SVG, die Schrift gesetzt. Taucht die originale Vektordatei des Beschrifters auf, wird das Lockup ersetzt.
