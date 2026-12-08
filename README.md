# Push-Erinnerungen für „Meine Aufgaben“

Dieses Repository enthält nur den Zeitplan. Die App selbst liegt unter
https://meine-aufgaben-xo6pal-preview.freebuff.site, der Server-Teil läuft dort
als Cloudflare Worker mit einer D1-Datenbank.

## Was der Workflow macht

Alle 5 Minuten (GitHub-Cron) ruft `.github/workflows/push-cron.yml` den
Endpunkt `POST /api/push/run` auf. Der Worker prüft für jedes gespeicherte
Gerät die Ortszeit: Ist die eingestellte Uhrzeit erreicht und heute noch nichts
geschickt, geht eine Web-Push-Nachricht über Apples Push-Dienst (APNs) an das
iPhone. Pro Gerät und Tag höchstens eine Meldung.

Der Aufruf braucht kein Geheimnis: Ohne Uhrzeit-Fälligkeit passiert nichts.
Ein Test-Versand (`?force=1`) ist dagegen nur mit Token möglich, das als
Secret `PUSH_RUN_TOKEN` im Worker liegt.

## Grenzen

- GitHub-Cron läuft nicht exakt: Verzögerungen von einigen Minuten sind normal,
  in Spitzenzeiten auch mehr.
- Scheduled Workflows werden nach 60 Tagen ohne Aktivität im Repository von
  GitHub pausiert (E-Mail-Hinweis); dann einen Commit machen oder den Workflow
  im Actions-Tab einmal manuell starten.
- Das Handy muss online sein; nachträglich zugestellt wird nichts.

## Ausschalten

- Workflow im Actions-Tab pausieren/deaktivieren, oder
- in der App unter Einstellungen → Erinnerung „Push ausschalten“ wählen, oder
- die tägliche Erinnerung in der App abschalten (das Abo bleibt, wird aber
  nicht mehr beliefert).
