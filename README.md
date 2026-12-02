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

Die Zugangsdaten werden lokal auf dem Computer des Nutzers gespeichert.

Für die Verschlüsselung wird Windows Data Protection API (DPAPI) mit dem Geltungsbereich `CurrentUser` verwendet.

Dadurch werden die gespeicherten Zugangsdaten an das jeweilige Windows-Benutzerkonto gebunden und nicht im Klartext in den entsprechenden Dateien abgelegt.

Der Betreiber von TwitchNotifier erhält keine zentrale Kopie dieser Zugangsdaten.

## 5. Weitergabe von Daten an Drittanbieter

TwitchNotifier kommuniziert mit den jeweils verbundenen Plattformen:

- **Twitch:** Zur Anmeldung und Abfrage des Live-Status.
- **Meta / Facebook:** Zur Anmeldung, zum Abruf verwalteter Seiten und zur Veröffentlichung von Beiträgen.
- **Discord:** Zur Übermittlung von Benachrichtigungen über Webhooks.

Bei diesen Vorgängen gelten zusätzlich die Datenschutzbestimmungen der jeweiligen Anbieter.

## 6. Speicherdauer und Löschung

Die Zugangsdaten bleiben lokal gespeichert, bis der Nutzer die jeweilige Verbindung innerhalb von TwitchNotifier trennt oder die gespeicherten Daten anderweitig löscht.

Bei einer Trennung werden die zugehörigen lokal gespeicherten Zugangsdaten gelöscht.

Bereits an Facebook oder Discord übermittelte Beiträge und Nachrichten werden dadurch nicht automatisch gelöscht.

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
