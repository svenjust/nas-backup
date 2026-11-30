# Datenschutzerklärung für NAS-Backup

Stand: 30. November 2026

## Betreiber und Kontakt

Diese private Anwendung wird betrieben von:

Sven Just  
Kontakt: sven.just.hannover@gmail.com

## Zweck der Anwendung

NAS-Backup dient ausschließlich dazu, Dateien aus meinem eigenen Google-Konto auf meinem lokalen NAS mit OpenMediaVault zu sichern. Die Anwendung wird nicht als Dienst für andere Personen angeboten.

## Zugriff auf Google-Drive-Daten

Die Anwendung verwendet rclone und die Google Drive API. Nach meiner ausdrücklichen Autorisierung greift sie lesend auf Dateiinhalte und die für die Sicherung erforderlichen Metadaten zu, beispielsweise Dateinamen, Ordnerstruktur und Änderungszeitpunkte.

Die Berechtigung ist auf `drive.readonly` beschränkt. Dateien in Google Drive werden durch die Anwendung weder verändert noch gelöscht.

## Speicherung und Verwendung

Heruntergeladene Dateien werden auf meinem NAS gespeichert. Ältere oder in Google Drive gelöschte Dateistände können dort als Sicherung erhalten bleiben. Protokolle der Sicherung können Dateinamen, Übertragungsinformationen und Fehlermeldungen enthalten.

Die Daten werden ausschließlich zur Datensicherung und Wiederherstellung verwendet. Sie werden nicht verkauft, für Werbung ausgewertet oder zum Training von KI-Modellen verwendet.

Die Backup-Dateien werden nicht auf dieser Website oder in ihrem GitHub-Repository veröffentlicht.

## Aufbewahrung und Löschung

Sicherungen und archivierte Dateistände bleiben bis zu ihrer manuellen Löschung oder einer von mir eingerichteten Aufbewahrungsregel auf dem NAS gespeichert. Eine Löschung in Google Drive löscht daher nicht automatisch vorhandene Sicherungen.

## Widerruf des Zugriffs

Ich kann die Autorisierung jederzeit in den Verbindungseinstellungen meines Google-Kontos widerrufen. Danach ist ohne erneute Autorisierung keine weitere Sicherung möglich. Bereits auf dem NAS gespeicherte Dateien bleiben erhalten und können dort separat gelöscht werden.

## Diese Informationswebsite

Diese Website wird über GitHub Pages bereitgestellt. Sie bietet keine Anmeldung bei Google an und erhält keinen Zugriff auf meine Drive-Dateien oder meine Zugangstokens.

Ich setze auf dieser Website keine eigenen Analyse- oder Werbetracker ein. GitHub protokolliert beim Besuch von GitHub-Pages-Websites IP-Adressen zu Sicherheitszwecken.

Weitere Informationen enthält die [Datenschutzerklärung von GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

[Zurück zur Startseite](./)
