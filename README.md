# Datenschutzerklärung für TwitchNotifier

**Stand: Dezember 2026**

## 1. Verantwortlicher

Verantwortlich für die Verarbeitung personenbezogener Daten im Zusammenhang mit TwitchNotifier ist:

**Betreiber:** Kundi
**Kontakt:** kartoffelsalatsahne@gmail.com  

Die Angaben zum Verantwortlichen müssen vor der Veröffentlichung vollständig und korrekt ergänzt werden.

## 2. Über TwitchNotifier

TwitchNotifier ist eine Windows-Desktop-Anwendung, mit der Nutzer den Live-Status ihres eigenen Twitch-Kanals überwachen und Benachrichtigungen auf verbundenen Plattformen veröffentlichen können.

Unterstützt werden derzeit:
- Twitch
- Facebook-Seiten
- Discord-Webhooks

Die Anwendung verarbeitet Daten lokal auf dem Computer des jeweiligen Nutzers. Es wird vom Betreiber kein eigener zentraler Server zur Speicherung der Zugangsdaten der Nutzer betrieben.

## 3. Verarbeitete Daten

### Twitch

Bei der Verbindung mit Twitch können insbesondere folgende Daten verarbeitet werden:
- Twitch-Zugriffstoken
- Twitch-Aktualisierungstoken (Refresh Token)
- Twitch-Benutzername und Benutzerkennung
- Informationen über den Live-Status des verbundenen Kanals

### Facebook

Bei der Verbindung mit Facebook können folgende Daten verarbeitet werden:
- Facebook-Zugriffstoken
- Kennung und Name der ausgewählten Facebook-Seite
- Informationen über die verwaltete Seite

Die Anwendung verwendet diese Daten, um die ausgewählte Facebook-Seite zu identifizieren und Beiträge zu veröffentlichen.

### Discord

Bei der Verbindung mit Discord wird eine Webhook-Adresse gespeichert. Diese wird verwendet, um Benachrichtigungen an den vom Nutzer ausgewählten Discord-Kanal zu senden.

## 4. Speicherung und Sicherheit

TwitchNotifier speichert bestimmte Daten lokal auf dem Computer des Nutzers im Windows-Benutzerprofil unter %LocalAppData%\TwitchNotifier.

Zugangsdaten:

Twitch-Zugriffstokens sowie Facebook-Zugriffstokens und Discord-Webhooks werden mithilfe der Windows Data Protection API (DPAPI) mit dem Geltungsbereich CurrentUser verschlüsselt gespeichert. Dadurch sind diese Daten an das jeweilige Windows-Benutzerkonto gebunden.

Weitere Anwendungsdaten:

Watchlists, Wortfilter und Social-Media-Einstellungen werden in lokalen JSON-Dateien gespeichert. Diese Dateien werden nicht zusätzlich durch DPAPI verschlüsselt.

Der Betreiber von TwitchNotifier betreibt keinen eigenen zentralen Server zur Speicherung dieser Daten und erhält keine zentrale Kopie der lokal gespeicherten Zugangsdaten oder Anwendungseinstellungen.

## 5. Weitergabe von Daten an Drittanbieter

TwitchNotifier kommuniziert mit den jeweils verbundenen Plattformen:

- **Twitch:** Zur Anmeldung und Abfrage des Live-Status.
- **Meta / Facebook:** Zur Anmeldung, zum Abruf verwalteter Seiten und zur Veröffentlichung von Beiträgen.
- **Discord:** Zur Übermittlung von Benachrichtigungen über Webhooks.

Bei diesen Vorgängen gelten zusätzlich die Datenschutzbestimmungen der jeweiligen Anbieter.

## 6. Speicherdauer und Löschung

Die lokal gespeicherten Daten bleiben grundsätzlich erhalten, bis sie vom Nutzer innerhalb der Anwendung entfernt oder die entsprechenden Dateien manuell gelöscht werden.

Zugangsdaten können über die jeweiligen Trennungs- und Löschfunktionen der Anwendung entfernt werden. Watchlists, Wortfilter und Social-Media-Einstellungen werden entsprechend den verfügbaren Funktionen verwaltet.

Beim regulären Beenden der Anwendung werden die genannten Dateien nicht automatisch gelöscht.

Bereits an Facebook oder Discord übermittelte Beiträge und Nachrichten werden durch das Entfernen lokaler Zugangsdaten oder Einstellungen nicht automatisch gelöscht.

Eine Deinstallation der Anwendung garantiert nicht automatisch die Entfernung der lokal gespeicherten Daten.

## 7. Rechte der Nutzer

Betroffene Personen haben im Rahmen der gesetzlichen Voraussetzungen insbesondere Rechte auf:
- Auskunft über ihre personenbezogenen Daten
- Berichtigung unrichtiger Daten
- Löschung personenbezogener Daten
- Einschränkung der Verarbeitung
- Widerspruch gegen bestimmte Verarbeitungen
- Beschwerde bei einer zuständigen Datenschutzaufsichtsbehörde

Anfragen können an die oben angegebene Kontaktadresse gerichtet werden.

## 8. Änderungen dieser Datenschutzerklärung

Diese Datenschutzerklärung kann angepasst werden, wenn sich die Funktionen von TwitchNotifier oder die zugrunde liegenden Datenverarbeitungen ändern.

Die jeweils aktuelle Fassung wird auf der offiziellen Datenschutzseite von TwitchNotifier veröffentlicht.

### Twitch-Chat

Bei Nutzung der Twitch-Chat-Funktion verarbeitet TwitchNotifier Chatnachrichten und zugehörige Benutzernamen aus dem verbundenen Twitch-Kanal.

Die Anwendung ermöglicht es dem Nutzer:

- bestimmte Chatnutzer über eine Watchlist zu beobachten,
- Nachrichten bestimmter Nutzer gesondert anzuzeigen,
- Nachrichten anhand einer vom Nutzer festgelegten Wortliste zu filtern,
- ausgewählte Chataktivitäten innerhalb der Anwendung anzuzeigen.

Die Verarbeitung erfolgt lokal auf dem Computer des Nutzers. Chatnachrichten können vorübergehend im Arbeitsspeicher der Anwendung gehalten und in der Benutzeroberfläche angezeigt werden.

Eine dauerhafte Speicherung von Chatnachrichten erfolgt nur, sofern eine entsprechende Speicherfunktion tatsächlich aktiviert und implementiert ist.

### Weitere lokal gespeicherte Anwendungsdaten

Neben den Zugangsdaten speichert TwitchNotifier bestimmte Anwendungseinstellungen lokal auf dem Computer des Nutzers.

Dazu gehören insbesondere:

- Watchlists mit den Twitch-Benutzernamen der beobachteten Personen
- Vom Nutzer festgelegte Wortfilter und Whitelists
- Weitere gespeicherte Einstellungen der Anwendung, sofern vorhanden

Diese Daten bleiben gespeichert, bis der Nutzer sie innerhalb der Anwendung entfernt oder die entsprechenden lokalen Dateien löscht.

Die gespeicherten Watchlists und Filter dienen ausschließlich der vom Nutzer gewünschten Überwachung und Filterung von Twitch-Chataktivitäten.
