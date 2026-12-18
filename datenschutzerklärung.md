# Datenschutzerklärung – GeneralKIs

**Stand: Entwurf vom 18. Dezember 2026**

## 1. Verantwortlicher

Verantwortlich für die Verarbeitung personenbezogener Daten im Zusammenhang mit GeneralKIs ist:

**[Vollständiger Name oder Firmenname]**  
[Anschrift]  
[Postleitzahl und Ort]  
Deutschland

E-Mail: [Datenschutz-/Kontakt-E-Mail-Adresse]

GeneralKIs ist ein Projekt zur Bereitstellung einer Desktop-Anwendung und zugehöriger Online-Dienste für die Nutzung und Verwaltung verschiedener KI-Anbieter.

## 2. Welche Daten wir verarbeiten

Je nach Nutzung von GeneralKIs können folgende personenbezogene Daten verarbeitet werden:

### 2.1 Benutzerkonto

Bei der Registrierung können folgende Angaben verarbeitet werden:

- Vorname und Nachname
- E-Mail-Adresse
- Passwort in gehashter Form
- Geschlecht, sofern angegeben
- Gewählte Anrede
- Zeitpunkt der Registrierung

Das Passwort wird nicht im Klartext gespeichert.

### 2.2 Sitzungs- und Gerätedaten

Zur Anmeldung und Verwaltung von Sitzungen verarbeiten wir insbesondere:

- Sitzungskennungen
- Gehashte Sitzungstoken
- Ablaufzeitpunkte von Sitzungen
- Gerätebezeichnungen, soweit übermittelt
- Zeitpunkte der Anmeldung und Abmeldung

### 2.3 Google-Anmeldung und Gemini-Verbindung

Wenn du dein Google-Konto mit GeneralKIs verbindest, werden über Google OAuth 2.0 die von dir freigegebenen Berechtigungen angefordert.

Je nach Freigabe können insbesondere folgende Daten verarbeitet werden:

- Google-Konto-E-Mail-Adresse
- Von Google bereitgestellte Kontoinformationen
- OAuth-Zugriffstoken und gegebenenfalls Aktualisierungstoken
- Informationen zum Verbindungsstatus

Die OAuth-Tokens werden in der Desktop-Anwendung lokal gespeichert. Soweit vom Betriebssystem unterstützt, wird hierfür die Electron-Funktion `safeStorage` zur Verschlüsselung verwendet.

Die angeforderten Google-Berechtigungen können den Zugriff auf Google-Cloud-Dienste umfassen. Eine solche Berechtigung wird nur im Rahmen der tatsächlich angebotenen Funktionen und der von dir erteilten Freigabe verwendet.

### 2.4 Kommunikation mit KI-Anbietern

Wenn du künftig KI-Funktionen über GeneralKIs verwendest, können deine eingegebenen Nachrichten, Anhänge und weitere für die Anfrage notwendige Informationen an den von dir ausgewählten KI-Anbieter übertragen werden.

Dabei gelten zusätzlich die Datenschutzbestimmungen und Nutzungsbedingungen des jeweiligen Anbieters.

Noch nicht freigeschaltete oder nicht implementierte KI-Verbindungen werden nicht als bereits verfügbare Funktionen vorausgesetzt.

## 3. Zwecke und Rechtsgrundlagen

Wir verarbeiten personenbezogene Daten zu folgenden Zwecken:

- Erstellung und Verwaltung von Benutzerkonten
- Authentifizierung und Sicherung von Benutzerkonten
- Verwaltung von Sitzungen und angemeldeten Geräten
- Herstellung und Verwaltung ausdrücklich gewünschter KI-Verbindungen
- Bereitstellung der angeforderten Funktionen
- Fehleranalyse und Schutz vor Missbrauch

Die Verarbeitung erfolgt, soweit einschlägig, auf Grundlage von Art. 6 Abs. 1 lit. b DSGVO zur Durchführung vorvertraglicher Maßnahmen und zur Erfüllung eines Vertrags, Art. 6 Abs. 1 lit. c DSGVO zur Erfüllung rechtlicher Pflichten sowie Art. 6 Abs. 1 lit. f DSGVO aufgrund berechtigter Interessen, insbesondere an der Sicherheit und Funktionsfähigkeit des Dienstes.

Soweit eine Einwilligung erforderlich ist, erfolgt die Verarbeitung auf Grundlage von Art. 6 Abs. 1 lit. a DSGVO. Eine Einwilligung kann jederzeit mit Wirkung für die Zukunft widerrufen werden.

## 4. Speicherung und eingesetzte Dienstleister

### 4.1 MongoDB Atlas

Für die Speicherung von Benutzerkonten und Sitzungsinformationen wird MongoDB Atlas eingesetzt.

Die derzeit eingerichtete Datenbank befindet sich in der Region Frankfurt, Deutschland (EU-Central-1).

Anbieter: MongoDB, Inc.  
Datenschutzinformationen: https://www.mongodb.com/legal/privacy-policy

### 4.2 Render

Für die öffentliche Bereitstellung der Website und gegebenenfalls späterer Backend-Dienste kann Render eingesetzt werden.

Anbieter: Render Services, Inc.  
Datenschutzinformationen: https://render.com/privacy

Welche Daten Render verarbeitet, hängt von den tatsächlich eingesetzten Hosting- und Backend-Funktionen ab.

### 4.3 Google

Für die Google-Anmeldung und die optionale Verbindung mit Google-Cloud-Diensten werden Google-Dienste verwendet.

Anbieter: Google Ireland Limited beziehungsweise die jeweils zuständige Google-Gesellschaft.

Datenschutzinformationen: https://policies.google.com/privacy

Google API Services User Data Policy:  
https://developers.google.com/terms/api-services-user-data-policy

Die Nutzung von Informationen aus Google APIs erfolgt entsprechend der Google API Services User Data Policy einschließlich der darin enthaltenen Limited-Use-Anforderungen.

Google-Daten werden nicht verkauft. Sie werden nicht für Werbung verwendet. Eine Weitergabe erfolgt nur, soweit sie für die ausdrücklich angeforderte Funktion erforderlich, rechtlich vorgeschrieben oder von dir freigegeben ist.

## 5. Speicherdauer

Personenbezogene Daten werden nur so lange gespeichert, wie dies für die jeweiligen Zwecke erforderlich ist oder gesetzliche Aufbewahrungspflichten bestehen.

Sitzungsdaten werden nach Ablauf oder Widerruf einer Sitzung nicht mehr für die Authentifizierung verwendet. Technische Löschfristen und Sicherungskopien können hiervon abweichen.

Lokale Google-Verbindungstoken können durch Trennen der Google-Verbindung aus der lokalen Anwendung entfernt werden.

## 6. Weitergabe an Dritte und Drittlandübermittlungen

Eine Übermittlung personenbezogener Daten erfolgt nur, soweit dies zur Bereitstellung der Funktionen, zur Erfüllung gesetzlicher Pflichten oder aufgrund einer sonstigen zulässigen Rechtsgrundlage erforderlich ist.

Bei der Nutzung externer KI-Anbieter werden die für die jeweilige Anfrage erforderlichen Inhalte an den ausgewählten Anbieter übermittelt.

Soweit Dienstleister Daten außerhalb des Europäischen Wirtschaftsraums verarbeiten, erfolgt dies nur unter Beachtung der gesetzlichen Voraussetzungen, insbesondere der Art. 44 ff. DSGVO.

## 7. Datensicherheit

Wir setzen angemessene technische und organisatorische Maßnahmen ein, um personenbezogene Daten vor Verlust, Missbrauch und unbefugtem Zugriff zu schützen.

Hierzu gehören insbesondere:

- Passwort-Hashing
- Sitzungsverwaltung und Ablaufzeiten
- Zugriffsbeschränkungen auf Datenbankebene
- Verschlüsselte Speicherung lokaler Google-Tokens, soweit vom Betriebssystem unterstützt
- Schutzmaßnahmen für die Kommunikation mit dem Backend

Eine vollständige Sicherheit der Datenübertragung und Datenspeicherung kann jedoch nicht garantiert werden.

## 8. Deine Rechte

Du hast nach Maßgabe der gesetzlichen Voraussetzungen insbesondere folgende Rechte:

- Recht auf Auskunft gemäß Art. 15 DSGVO
- Recht auf Berichtigung gemäß Art. 16 DSGVO
- Recht auf Löschung gemäß Art. 17 DSGVO
- Recht auf Einschränkung der Verarbeitung gemäß Art. 18 DSGVO
- Recht auf Datenübertragbarkeit gemäß Art. 20 DSGVO
- Recht auf Widerspruch gemäß Art. 21 DSGVO
- Recht auf Widerruf erteilter Einwilligungen

Zur Ausübung deiner Rechte kannst du uns unter der oben angegebenen Datenschutz-E-Mail-Adresse kontaktieren.

## 9. Beschwerderecht

Du hast das Recht, dich bei einer Datenschutzaufsichtsbehörde zu beschweren, wenn du der Ansicht bist, dass die Verarbeitung deiner personenbezogenen Daten gegen Datenschutzrecht verstößt.

## 10. Änderungen dieser Datenschutzerklärung

Wir können diese Datenschutzerklärung anpassen, wenn sich Funktionen, Datenverarbeitungen oder rechtliche Anforderungen ändern.

Die jeweils aktuelle Fassung wird auf der Website von GeneralKIs veröffentlicht.

## 11. Kontakt

Bei Fragen zum Datenschutz kannst du uns unter folgender Adresse kontaktieren:

**[Datenschutz-E-Mail-Adresse]**

---

**Hinweis:** Diese Datenschutzerklärung muss vor der Veröffentlichung an die tatsächliche Betreiberidentität, die eingesetzten Dienstleister, die Datenflüsse und die endgültige technische Umsetzung angepasst werden.
