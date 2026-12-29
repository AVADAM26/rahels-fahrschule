# Rahels Fahrschule · Projektbeschreibung für Claude

Diese Datei zuerst lesen, bevor am Projekt gearbeitet wird. Sie geht allen anderen Anleitungen vor.

## Wichtigste Regel

**Nichts verändern, ohne es vorher mit Dani (Daniel Muccio) abzusprechen.** Zuerst sagen, was du ändern willst und warum, dann auf ein Ja warten. Dani leitet dieses Projekt, Adi (Adrian von Arb) hat den ersten Entwurf gebaut und arbeitet derzeit an GuardOpS.

## Worum es geht

Eigene Webseite für Rahel Schaffner, Fahrlehrerin in Gelterkinden BL (Kategorie B, VKU). Auftrag von Rahel an Dani, Dezember 2026. Rahel ist auch eine der acht Fahrlehrer/innen der Verkehrsschule Oberbaselbiet (Repo `AVADAM26/vku-entwurf`).

- Status: **Entwurf**, für Suchmaschinen gesperrt (`noindex` in allen HTML-Dateien und `robots.txt`). Beides erst beim Livegang entfernen, siehe README.
- Konzept und Umsetzung: AVADAM. In Texten immer „AVADAM“, ohne Bindestrich.

## Wünsche von Rahel und Dani (1.12.2026)

- **Buchung über Rahels Apple-Kalender.** Umgesetzt mit Cal.com, angeschlossen an ihren iCloud-Kalender, damit es keine Doppeltermine gibt. Einrichtung in `BUCHUNG.md`. **Entscheid Rahel (1.12.2026): Sie bestätigt jede Buchung selbst.** In Cal.com bei jeder Terminart „Bestätigung erforderlich“ einschalten. Der Zeitraum ist trotzdem sofort blockiert.
- **Farben** wie Rahels Wix-Entwurf und ihr Auto: schwarz, weiss, das L-Blau `#0F76D8`.
- **Menü** wie bei Rahel: Fahrstunden, Theorie, Weg zum Führerausweis, Über mich, Kontakt, dazu „Termin buchen“.
- **Weg zum Führerausweis und FAQ** sind von der Seite der Verkehrsschule übernommen (`vku-entwurf/neu-ab-2027.html` und `vku-entwurf/index.html#faq`). Ändert sich dort etwas, hier nachziehen (auch das FAQPage-JSON-LD unten in `index.html`). Einzige Anpassung: Schritt 4 zeigt auf Rahel statt auf das Team.
- **Theorie:** Links zu den drei Theorielokalen der Verkehrsschule, **Gelterkinden zuerst**, Sprung direkt zur Terminauswahl des Lokals (`https://verkehrsschule-oberbaselbiet.ch/#lokal-<id>`, echte Domain seit 23.12.2026, vorher die Vorschau auf GitHub). Die IDs an den Lokal-Karten gibt es dort seit 1.12.2026. In der Frage „Wann kann ich Fahrstunden nehmen?“ zeigen „Nothelferkurs“ und „den VKU“ ebenfalls aufs Lokal Gelterkinden (Dani, 23.12.2026).
- **Hell/Dunkel:** Am Computer und Laptop (ab 1024 px) richtet sich die Seite automatisch nach dem Gerät, ohne Schalter. Auf Handy und Tablet (bis 1023 px) gibt es zusätzlich einen Schalter, die Wahl wird gemerkt. Gilt auch für Impressum und Datenschutz.
- **Abstände zwischen Knöpfen symmetrisch:** gleicher Abstand waagrecht und senkrecht (`gap` in einer Knopfreihe, nie nur `column-gap`), gleiches Innenpolster links und rechts, auch mit Icon. Bei jeder neuen Knopfgruppe prüfen. Auch die Abstände rund um Knopfreihen gleich halten (im Hero: Knöpfe bis Foto = `--hero-abstand`, Text bis Knöpfe bewusst etwa 15 % näher, damit Text und Knöpfe zusammengehören). (Rahel ist das bei Garden Park aufgefallen.)
- **Fotos:** Von Adrian, 20.12.2026, Originale auf `E:\Claude\Projekte\Rahels Fahrschule\Fotos Adi`. Dani hat zwei umbenannt: 1A = A7408377, 1B = A7408379. Hero am Computer 1A (Daumen hoch, Hand zum Logo, sie lacht von innen heraus), quer 3:2 (`bilder/hero-*.webp`). Auf dem Handy bis 600 px A7408372, Hochformat, beide Hände zum Logo, 4:5 (`bilder/hero-hoch-*.webp`). „Über mich“ 1B, unten rund 17 % Gras weg, damit es 4:5 ist (`bilder/rahel-*.webp`), am Computer links neben den Angaben, auf dem Handy darüber (Dani, 23.12.2026). Vorgemerkt: A7408364 als Facebook-Titelbild. Cockpitfoto kam von Rahel (26.12.2026).
- **Logo:** Rahels echtes Logo (Vektor-PDF von Rahel, 1.12.2026, in `logo/`). Auf der Seite einmal als SVG-Symbol `#rf-logo` oben im HTML, verwendet im Kopf, im Hero und im Fuss. Schreibschrift und Rand passen sich an: dunkel weisse Schrift wie auf dem Auto, hell schwarze Schrift wie auf Rahels Bild. Farben des Logos (Grau, Blau `#3871C1`) nicht verändern. Auf allen Geräten ist das kleine Logo oben unsichtbar, bis man am grossen Logo vorbeigescrollt hat, dann blendet es mit dem Scrollen mit ein: Start, sobald die Oberkante des grossen Logos unter der Kopfzeile verschwindet, kurz vor Schluss rund 90 %, voll, wenn das grosse Logo ganz dahinter ist. Das grosse Logo im Hero ist zugleich die Hauptüberschrift (h1), einen Titel „Fahren lernen. Bei Rahel.“ gibt es nicht mehr (Dani: das Logo sagt alles). Menü in der Kopfzeile mit viel Luft zwischen den Punkten.

## Gutschein (geplant, Dani 21.12.2026)

Freier Betrag. Gültigkeit klärt Dani mit Rahel. Eingebaut ist bisher nur die Zeile „Gutschein“ in den Preisen statt „Mehrfachabo“ (Dani, 23.12.2026): ganze Zeile klickbar, öffnet WhatsApp mit einer Anfrage an Rahel. Ob daraus Variante A oder B wird, hängt von Rahels Antwort ab.

- **Variante A, mit TWINT:** Rahel registriert sich im TWINT Business Portal (mit dem privaten TWINT-Konto geht es nicht). Gebühr laut TWINT 1.35 % plus CHF 0.30 pro Zahlung, keine Fixkosten. Ablauf auf der Seite wie beim Anfrageformular: Gutschein wählen, Angaben eintragen, geht per WhatsApp an Rahel, danach Knopf „Mit TWINT bezahlen“ (Zahlungslink aus dem Portal). Rahel schickt den Gutschein als PDF aus einer Vorlage in ihrem Design. Vollautomatisch (Shop mit Zahlungsanbieter) bewusst nicht, lohnt sich nicht.
- **Variante B, ohne TWINT:** Gutschein auf der Seite erwähnen und klickbar machen, es öffnet sich ein Fenster, in dem man Rahel um einen Gutschein über einen Betrag bittet. Pflichtfelder Vorname, Name, Handynummer, Betrag, ohne die lässt es sich nicht absenden (Schutz vor Spam).

## Aus einer Hand (Vorschlag Dani, 21.12.2026)

Mit Logo und Adrians Fotos auch gestalten: Gutschein-Vorlage, Visitenkarten als Vektor und Vektor-PDF (druckfertig), Profilbild und Titelbild für Rahels Facebook-Seite in den Grössen, die Facebook verlangt. Alles einheitlich mit der Webseite.

- **Visitenkarte, vorgemerkt, noch nicht ändern** (Dani, 29.12.2026): Der QR-Code auf der Rückseite soll auf Rahels Seite zeigen (`https://rahelsfahrschule.ch`) statt auf die Verkehrsschule. Erst auf Danis Zeichen anpassen. Die Druckdateien auf E: haben noch den alten Code, so nicht drucken.

## Cockpit-Fenster (Test, Dani 26.12.2026)

- **Testseite `test-cockpit.html`**, Kopie von `index.html` mit vier Cockpit-Fenstern. Die richtige Seite ist unverändert, eingebaut wird erst nach Danis Ja. Danach oder bei einem Nein die Testseite löschen.
- **Idee:** Man sitzt auf dem Fahrersitz, bei Rahel im Auto. Das Cockpit erscheint nur in einzelnen Fenstern (66 % Bildschirmhöhe, weicher Übergang), nicht als Hintergrund der ganzen Seite. Das Foto steht fest, die Seite läuft darüber (`position:fixed` mit `clip-path`, geht auch auf dem iPhone). Bei „Bewegung reduzieren“ steht es normal im Fenster.
- **Stellen im Test:** vor Fahrstunden, vor Weg zum Führerausweis, vor Termin buchen, vor Kontakt (viertes auf Danis Wunsch, 26.12.2026, ihm gefällt es, Rahel muss noch zustimmen). Nicht direkt nach dem Hero, sonst stehen zwei Autofotos untereinander.
- **Foto** von Rahel (nur 1600 × 1200, Original in voller Grösse fehlt noch). Aussicht unscharf, Warnlampen, Kilometerstand und Radiosender entfernt. `bilder/cockpit-*.webp`, fürs Handy hochkant.
- **Autotür-Intro ist gestrichen** (Dani, 26.12.2026). Der alte Code steht in Commit `9c02736`.

## Preise und Domain

- Einzellektion 45 Minuten CHF 90.00, Doppellektion 90 Minuten CHF 180.00 (Rahel, 1.12.2026). Administration und Versicherungskosten einmalig CHF 100.00. Absagen bis 24 Stunden vor der Fahrstunde, sonst wird der volle Betrag verrechnet (Rahel, 29.12.2026). „Prüfungsfahrt mit meinem Auto“ und „Ausbildung“ sind gestrichen. Fahrlehrerin seit September 2024. VKU CHF 190.00 wie auf der Seite der Verkehrsschule, dort nachschauen, wenn er ändert.
- Domain: **`rahelsfahrschule.ch`** (ohne Bindestrich), definitiv, von Rahel bezahlt und gesichert (Dani, 23.12.2026). `rahels-fahrschule.ch` (hosttech, seit 2022) gehört ihr ebenfalls. Auf der Visitenkarte steht `rahelsfahrschule.ch`.

## Texte aus Sicht 2027

Die Seite geht erst 2027 online. Darum alle Texte so schreiben, als wäre es nie anders gewesen: kein „seit 2027“, kein „neu“, kein „gilt ab“, keine alten Regeln (Dani, 1.12.2026). Gleiche Regel wie bei der Verkehrsschule.

## Layout

Abschnittstitel ab 1200 px: Titel links, Text rechts (Spalten 1.35 zu 1, unten bündig), damit die Breite genutzt wird. Zwischen 1024 und 1199 px untereinander, Text bis 72 Zeichen breit. Auf dem Handy untereinander (Dani, 1.12.2026).

## Ton

Rahel soll als Mensch sichtbar werden, sympathisch und unkompliziert, nicht als Fahrschulunternehmen. Keine Werbesprache (Dani, 1.12.2026). Erster Titel: „Mit Spass gemeinsam zur Fahrprüfung.“ mit dem Gruss „Deine Fahrlehrerin Rahel“ in der Schreibschrift aus ihrem Logo.

**Texte schreibt Dani.** Alle Texte der Seite kommen von ihm (Entscheid 1.12.2026). Claude schreibt keine eigenen Texte und schlägt keine vor, sondern korrigiert nur Rechtschreibung, Kommas und Satzstellung, wenn Dani es verlangt. Die bisherigen Texte aus Adrians Entwurf sind Platzhalter, bis Danis Texte kommen.

## Aufbau

```
index.html        die ganze Seite, CSS und Skript inline
test-cockpit.html Testseite mit Cockpit-Fenstern, nicht verlinkt
impressum.html    Impressum
datenschutz.html  Datenschutz (muss angepasst werden, sobald Cal.com läuft)
assets/seite.css  Stil der Rechtsseiten
assets/fonts/     Switzer und Kaushan Script, lokal
bilder/           Fotos als WebP in mehreren Breiten
favicon.svg       L-Schild
apple-touch-icon.png  L-Schild als App-Symbol fürs iPhone
bilder/vorschau.jpg   Vorschaubild für geteilte Links (Logo auf Schwarz, 1200 × 630); beim Livegang og:url und og:image auf die echte Domain
logo/             Rahels Logo als Original-PDF
BUCHUNG.md        Anleitung Cal.com mit Apple-Kalender
LOGBUCH.md        was wann geändert wurde
```

Reines HTML, CSS und JavaScript, kein Build-Schritt, kein PHP. Inhalte stehen fertig im HTML.

## Eigenheiten

- Erzählperspektive: Rahel spricht in der Ich-Form, Besucher werden geduzt. Übernommene Texte der Verkehrsschule (Weg, FAQ) bleiben wie dort.
- Back-to-Top: zufällig eine Schweizer Ampel (rot, rot und gelb, grün, dann los) oder ein Pylon, der wackelt und abhebt.
- Footer: „Website by AVADAM“, Link in neuem Tab. Facebook als graues „f“-Signet.
- Fuss-Animation: Im Fuss steht zuerst nur Rahels Auto (gezeichneter Ford Puma). Kommt der Fuss ins Bild, fährt es rund 3 Sekunden nach links, dreht eine Runde genau um das Lenkrad im Logo, die gerade Spur verschwindet, der Ring wird zum Lenkrad und das Logo blendet ein. Verlässt man den Fuss, steht das Auto nach 2 Sekunden wieder parkiert und fährt beim nächsten Mal erneut. Ohne JavaScript oder mit „Bewegung reduzieren“ steht nur das Logo da.
- Externe Links immer `target="_blank" rel="noopener"`, Sprünge innerhalb der Seite nicht.
- Cal.com lädt erst, wenn man in die Nähe des Abschnitts scrollt (Tempo). Benutzername steht im Skript als `var CAL = ''`.
- Viele `TODO Rahel`-Kommentare im HTML: offene Angaben, die nur Rahel liefern kann. Nicht selbst ausfüllen, nichts erfinden. Auf der Seite stehen sie als rotes, fettes „folgt“, Fragen damit sind im Entwurf aufgeklappt. Vor dem Livegang: kein „folgt“ mehr, rote Regel und `open` an diesen Fragen entfernen.

## Vor jedem Commit prüfen

- Google PageSpeed bzw. lokal Lighthouse mit gzip-Server, Handy und Computer. Ziel Handy ≥ 95, Barrierefreiheit und Best Practices 100. SEO tiefer nur wegen `noindex` ist normal. Stand 1.12.2026: Handy 99, Computer 100.
- Screenshots Handy und Computer, hell und dunkel, Breiten 360, 390, 1024, 1440, 1920. Nichts darf seitlich überstehen.

## Git

- Vor dem Arbeiten `git pull`, kleine Commits mit deutscher Beschreibung.
- **Commits immer im Namen der Person, die gerade arbeitet**, nie nur als „claude“.
  - Dani: `scotlandbydan` mit `317312833+dmuccios24-oss@users.noreply.github.com`, nie mit seiner Gmail-Adresse (sonst blockt GitHub den Push).
  - Adi: `f5yct67kcv-source` mit `284693819+f5yct67kcv-source@users.noreply.github.com`.
- **Arbeit am Ende jeder Sitzung in `main` zurückführen.** Cloud-Sitzungen arbeiten auf einem Zweig `claude/…`: vor dem Ende `git pull origin main`, in `main` übernehmen, hochladen. Nur wenn Dani oder Adi zuerst prüfen wollen, Pull Request.
- Jede Änderung kurz in `LOGBUCH.md` eintragen.

## Doku

Nach grösseren Schritten die Projekt-Doku auf `E:\Claude\Projekte\Rahels Fahrschule` und in Obsidian unter „Projekte“ nachführen, und bei Ablage auf E: das Dokument `E:\Claude\00 Wo finde ich was.docx` aktualisieren.
