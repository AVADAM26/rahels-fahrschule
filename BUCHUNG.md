# Online-Buchung mit Rahels Apple-Kalender

Die Seite nutzt Cal.com (Gratis-Plan). Cal.com schaut in Rahels Apple-Kalender (iCloud), zeigt nur freie Zeiten und trägt jede Buchung dort ein. So gibt es keine Doppeltermine, auch wenn Rahel private Termine direkt im iPhone einträgt.

## Angaben von Rahel (31.12.2026)

- Benutzername bei Cal.com: `rahelsfahrschule`, Konto besteht. Auf der Seite noch nicht eingetragen, zuerst müssen die zwei Terminarten stehen.
- Montag bis Freitag ab 14.00 Uhr, Samstag den ganzen Tag. Genaue Endzeiten fehlen noch.
- 30 Minuten Pause zwischen zwei Fahrstunden. In Cal.com nur „After event: 30 minutes“, nicht auch noch vorher, sonst können es 60 werden.
- Buchen bis 48 Stunden vorher („Minimum notice“).
- So weit im Voraus wie möglich, also „Limit future bookings“ aus.
- Die zwei Vorlagen von Cal.com (15 und 30 Minuten) ausschalten oder löschen, sie sind sonst öffentlich buchbar.

## Was Rahel braucht

- Ihre Apple-ID mit Zwei-Faktor-Authentifizierung (ist bei fast allen schon an).
- Etwa 20 Minuten, am besten zusammen mit Dani (Bildschirm teilen).

## Schritte

1. **Konto bei Cal.com anlegen** auf cal.com. Benutzername wählen, zum Beispiel `rahels-fahrschule`. Diesen Namen braucht Dani für die Seite.
2. **App-spezifisches Passwort bei Apple erstellen.** Auf account.apple.com anmelden, „Anmeldung und Sicherheit“, „App-spezifische Passwörter“, ein neues erstellen, Name zum Beispiel „Cal.com“. Das Passwort kopieren. (Das normale Apple-Passwort funktioniert dort nicht.)
3. **Apple-Kalender in Cal.com verbinden.** In Cal.com unter Einstellungen, Kalender, „Kalender hinzufügen“, „Apple Calendar“ installieren, Apple-ID und das App-Passwort eingeben.
4. **Kalender wählen.** Festlegen, welche Kalender auf Konflikte geprüft werden (alle, in denen Rahel Termine hat) und in welchen Kalender neue Buchungen kommen (zum Beispiel einen eigenen Kalender „Fahrschule“).
5. **Verfügbarkeit einstellen.** Wochentage und Zeiten, an denen Fahrstunden möglich sind.
6. **Terminarten anlegen:** Einzellektion 45 Minuten (CHF 90.00) und Doppellektion 90 Minuten (CHF 180.00), Angaben von Rahel, 1.12.2026. Pro Terminart einstellen:
   - Pufferzeit vor und nach dem Termin (Fahrt zum Treffpunkt).
   - Mindestvorlauf (zum Beispiel 24 Stunden).
   - **Bestätigung erforderlich: EIN** (Entscheid Rahel, 1.12.2026). Rahel bestätigt jede Buchung kurz per Mail oder in der App, der Zeitraum ist aber sofort blockiert, niemand sonst kann ihn buchen.
     **Wichtig:** Die Einstellung, dass unbestätigte Buchungen den Zeitraum blockieren, muss eingeschaltet bleiben (laut Cal.com ist sie das von selbst). Sonst könnten zwei Leute dieselbe Zeit anfragen. Lehnt Rahel eine Anfrage ab, wird die Zeit automatisch wieder frei.
   - Abfragefelder: Name, Handynummer, Stand (zum Beispiel „Lernfahrausweis vorhanden?“).
7. **Dani Bescheid geben** mit dem Benutzernamen. Dani trägt ihn in `index.html` ein (`var CAL = 'rahels-fahrschule';`), dann erscheint der Kalender direkt auf der Seite und die Anfrage per WhatsApp rutscht in „Lieber zuerst schreiben?“.

## Wichtig

- Termine, die Cal.com im Apple-Kalender eingetragen hat, dort nicht von Hand verschieben, sondern in Cal.com. Sonst kann die Abstimmung durcheinandergeraten.
- Sobald die Buchung läuft, muss `datenschutz.html` ergänzt werden (Cal.com als Anbieter, welche Daten bei einer Buchung gespeichert werden).
