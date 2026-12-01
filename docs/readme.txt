### Dokumentation ###

# Beschreibung
Die Kutscher-Auswahl findet folgendermaßen statt:
- Alle Mitglieder der Ränge R3, R4 und R5, deren Aktivität größer 0 ist (der Wert ist noch unklar, vmtl. aber die wöchentliche Aktivität) kommen in den Kutscher-Pool
- Mitglieder, die länger nicht gefahren sind, werden bevorzugt (hierfür ist das Datum der letzten Fahrt relevant)
- Dienstag und Samstag fahren R4/R5, die restlichen Tage R3

# Technischer Teil
CronJob triggert täglich um 0:30 die Aktualisierung
https://console.cron-job.org/jobs/8988216
Ein GitHub-Token ist hinterlegt, das entweder zum Monats- oder Jahresende abläuft und neu erstellt bzw. ersetzt werden muss

Der CronJob triggert die update.py, mit der die Daten über die API abgerufen und in die data.json und members.json geschrieben werden

Die Änderung triggert den Rebuild der Seite.
