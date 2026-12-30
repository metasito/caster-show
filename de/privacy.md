---
layout: page
lang: de
ref: privacy
permalink: /de/privacy/
title: "Datenschutzerklärung"
description: "Was Caster Show auf deinem Gerät speichert, was es verlässt und wer es erhält. Kein Konto, keine eigene Analyse, kein Tracking."
lead: "Für die Caster-Show-Apps auf iPhone, iPad, Apple TV, Android und Google TV und für diese Website."
---

<div class="glance" markdown="1">

## Auf einen Blick

- Kein Konto, keine eigene Werbung, keine eigene Analyse, kein Tracking. Wir betreiben keinen Server und sehen nicht, was du im Web öffnest oder anschaust.
- Verlauf, Lesezeichen, Tabs, Cookies und verbundene Fernseher werden nur auf deinem Gerät gespeichert.
- Die App verbindet sich mit den Websites, die du öffnest, mit deinem Fernseher in deinem eigenen Netzwerk und mit den Servern der Werbeblocker-Listen.
- Die App enthält die Cast-Software von Google für Chromecast. Ihre Analyseprotokolle haben wir ausgeschaltet. Laut Google sendet sie weiterhin Diagnosedaten, den ungefähren Standort und, wenn die Geräteliste von Google verwendet wird, Nutzungsdaten an Google.
- Die Kamera wird nur verwendet, um den Code auf deinem Fernseher zu scannen. Was sie sieht, wird weder gespeichert noch gesendet.
- Wenn du uns schreibst, verwenden wir deine E-Mail nur, um dir zu antworten.
- Auf Android und Google TV ist einiges anders, vor allem was die Software von Google sendet: siehe [Abschnitt 11](#android).

</div>

Stand: {{ site.privacy_date[page.lang] }}

## 1. Wer verantwortlich ist {#controller}

<address>
{{ site.developer_name }}<br>
{{ site.postal_address }}<br>
E-Mail: {% include email.html %}
</address>

Der Entwickler ist eine Privatperson mit Sitz in der Schweiz und Verantwortlicher im Sinne des Schweizer Bundesgesetzes über den Datenschutz (DSG) und, soweit anwendbar, der Datenschutz-Grundverordnung der EU (DSGVO). Schreib bei allen Fragen zu dieser Erklärung an die obige Adresse.

## 2. Was auf deinem Gerät bleibt {#on-device}

Caster Show ist ein Browser. Wie jeder Browser merkt er sich Dinge, damit er nützlich ist, und zwar auf deinem iPhone oder iPad. Nichts davon wird an uns gesendet: Wir haben keinen Server, der es empfangen könnte.

- **Besuchte Seiten:** Adresse, Titel und Zeitpunkt, höchstens 5000 Besuche. Private Tabs werden nie aufgezeichnet.
- **Abgespielte Videos:** die Adresse des Videos, seine Seite, der Titel, die Stelle, an der du aufgehört hast, und wo es lief, höchstens 200. Das kannst du unter Einstellungen → Datenschutz → **Videoverlauf speichern** ausschalten. Private Tabs werden nie aufgezeichnet.
- **Lesezeichen und Favoriten:** höchstens 1000.
- **Offene Tabs:** Adresse und Titel von bis zu 30 Tabs, damit sie nach einem Neustart wieder da sind. Private Tabs werden nicht behalten.
- **Cookies und Websitedaten:** was die besuchten Websites speichern, wie in jedem Browser. Bei privaten Tabs liegen sie nur im Arbeitsspeicher und verschwinden, wenn der Tab geschlossen wird.
- **Einstellungen und Entscheidungen pro Website:** deine Suchmaschine, Untertitel, Sprungzeiten sowie die Websites, bei denen du das Blockieren ausgeschaltet, die Desktop-Version verlangt oder ein Element ausgeblendet hast.
- **Verbundene Apple TVs:** der Name des Fernsehers, eine zufällige Kennung und ein geheimer Schlüssel. Der Schlüssel liegt im Schlüsselbund des Geräts und wird nicht mit iCloud synchronisiert. Die App speichert ausserdem eine eigene zufällige Kennung, an der ein verbundener Fernseher dein Gerät erkennt, und den zuletzt verwendeten Fernseher.
- **Werbeblocker-Listen:** die heruntergeladenen Listen und der Zeitpunkt der letzten Aktualisierung.
- **Aktivitätsprotokoll:** eine Liste dessen, was die App auf den geöffneten Seiten getan hat, höchstens 300 Zeilen, nur im Arbeitsspeicher. Es verschwindet, wenn die App beendet wird.
- **Debug-Protokoll:** standardmässig aus. Wenn du den Debug-Modus einschaltest, schreibt die App eine Protokolldatei (höchstens 2 MiB), die Websites nennt, aber keine vollständigen Adressen, Cookies oder Schlüssel. Sie bleibt auf dem Gerät, solange du sie nicht selbst teilst, und wird bei ausgeschaltetem Debug-Modus 7 Tage nach dem letzten Eintrag gelöscht.

**Auf dem Apple TV** speichert die App Caster Show die Namen der verbundenen iPhones und iPads mit ihren geheimen Schlüsseln (im Schlüsselbund), eine eigene zufällige Kennung und die Zahl fehlgeschlagener Verbindungsversuche. Einen Verlauf führt sie nicht. Die Angaben zu einem Video, das sie abspielt (siehe Abschnitt 3), liegen im Arbeitsspeicher und werden verworfen, wenn das Video endet.

Verlauf, Videoverlauf, Debug-Protokoll und die Schlüssel der Fernseher sind von Geräte-Backups ausgenommen. Die übrigen Daten der App können Teil deines iCloud- oder Computer-Backups sein, falls du eines verwendest. Das ist eine Sache zwischen dir und Apple.

## 3. Was dein Gerät verlässt, und an wen {#recipients}

### Websites und die Suchmaschine

Wenn du eine Seite öffnest, verbindet sich dein Gerät mit dieser Website und den Diensten, die sie einbindet, wie bei jedem Browser. Sie erhalten deine IP-Adresse, Angaben zu Gerät und Browser sowie ihre eigenen Cookies. Was du im Adressfeld als Suche eingibst, geht an die Suchmaschine, die du in den Einstellungen gewählt hast (standardmässig Google; sonst Bing, DuckDuckGo, Ecosia oder Yahoo). Die App blockiert auf diesen Seiten viele Werbeanzeigen und Tracker, aber nicht alle. Für den Umgang mit diesen Daten ist die jeweilige Website oder Suchmaschine verantwortlich; es gelten deren Datenschutzerklärungen.

Um zu prüfen, ob ein Video abgespielt werden kann, und um kleine Bilder im Videoverlauf zu zeigen, ruft die App das Video und das Bild der Seite auch selbst bei der Website ab, die sie bereitstellt.

### Dein Fernseher, in deinem eigenen Netzwerk

- **Apple TV mit der App Caster Show.** Beim Verbinden nennt dein iPhone dem Fernseher seinen Namen sowie die zufällige Kennung und die Version der App; dieser erste Austausch ist nicht verschlüsselt. Für ein Video, das du abspielst, sendet es dessen Adresse, Titel, Website, eine Bildadresse, deine Untertitel- und Toneinstellungen und die Position. Gibt eine Website das Video nur an die Seite heraus, die es gezeigt hat, werden auch die Adresse der Seite und die Cookies der Website für dieses Video gesendet. Die Angaben zum Video und die Cookies werden verschlüsselt übertragen und nur an einen Fernseher, den du verbunden hast. Alles bleibt innerhalb deines Netzwerks. Der Fernseher holt das Video dann selbst von der Website.
- **AirPlay.** Die App übergibt das Video an iOS, das es an das gewählte AirPlay-Gerät sendet. Das erledigt die Software von Apple.
- **Chromecast und Google TV.** Die App sendet dem gewählten Gerät Adresse, Titel und Website des Videos. Der Chromecast führt den Player von Google aus und holt das Video selbst. Siehe auch «Google» weiter unten.
- **Über das iPhone (Relay).** Bei manchen Videos holt das iPhone das Video und reicht es an den Fernseher weiter. Diese Verbindung bleibt in deinem WLAN und ist nicht verschlüsselt: Jemand anderes im selben Netzwerk könnte sehen, welches Video weitergereicht wird.

Für die Suche nach Fernsehern braucht die App den Zugriff auf das lokale Netzwerk. Die Namen der Geräte in der Nähe dienen dazu, die Liste anzuzeigen, und werden nirgendwohin gesendet.

### Google (die Cast-Software) {#google}

Um Chromecast-Geräte zu finden und zu steuern, enthält die App für iPhone und iPad das Cast SDK von Google. Es wird beim Start der App geladen. Ihre Analyseprotokolle haben wir ausgeschaltet; das ist der Teil, der laut Google bei jedem Hochladen von Protokollen eine Gerätekennung mitsendet. Laut Google erfasst die Software weiterhin automatisch **Diagnose- und Leistungsdaten, den ungefähren Standort sowie Nutzungsdaten, wenn die Geräteliste oder die Steuerung von Google Cast verwendet wird**. Google verwendet sie, um die Zuverlässigkeit und Leistung seiner Cast-Software zu überwachen und zu verbessern. Diese Daten gehen direkt von deinem Gerät an Google. Wir erhalten sie nicht und können sie nicht einsehen. Die Apple-TV-App enthält diese Software nicht.

Empfänger: Google LLC, 1600 Amphitheatre Parkway, Mountain View, CA 94043, USA (für Nutzerinnen und Nutzer im Europäischen Wirtschaftsraum und in der Schweiz nennt Google die Google Ireland Limited, Gordon House, Barrow Street, Dublin 4, Irland, als Verantwortliche für ihre Dienste). Datenschutzerklärung von Google: [policies.google.com/privacy](https://policies.google.com/privacy?hl=de).

### Die Werbeblocker-Listen {#lists}

Der Werbeblocker arbeitet mit den öffentlichen Filterlisten EasyList und EasyList Italy. Die App lädt sie beim ersten Start herunter und erneut, wenn sie älter als vier Tage sind oder wenn du auf «Aktualisieren» tippst. Wie bei jedem Download erhält der Server deine IP-Adresse und technische Angaben zur Anfrage. Über das, was du im Web öffnest, wird nichts gesendet.

- `easylist.to`, herausgegeben von den Autoren von EasyList und ausgeliefert über Cloudflare, Inc. und GitHub, Inc. (USA).
- `easylist-downloads.adblockplus.org`, betrieben von der eyeo GmbH, Kunibertsgasse 10, 50668 Köln, Deutschland ([Datenschutzerklärung](https://adblockplus.org/privacy)).

### Apple

Du beziehst die Apps aus dem App Store von Apple; dafür gilt die Datenschutzerklärung von Apple. Wenn du auf deinem Gerät zugestimmt hast, Analysedaten mit App-Entwicklern zu teilen, gibt uns Apple Absturzberichte und Nutzungsstatistiken in einer Form, die dich nicht identifiziert. Einen anderen Absturz- oder Analysedienst verwenden wir nicht.

### Wenn du uns schreibst

Wenn du uns eine E-Mail schickst, erhalten wir deine Adresse und alles, was du schreibst oder anhängst, etwa ein Debug-Protokoll, das du teilen wolltest. Wir verwenden das nur, um dir zu antworten und das Problem zu beheben. Unser E-Mail-Anbieter verarbeitet diese Nachrichten in unserem Auftrag.

### Diese Website

Diese Website liegt bei GitHub Pages (GitHub, Inc., USA). GitHub protokolliert die IP-Adresse der Besucherinnen und Besucher aus Sicherheitsgründen. Die Website setzt keine Cookies, lädt nichts von anderen Servern und verwendet keine Analyse.

## 4. Wozu, und auf welcher Rechtsgrundlage {#basis}

- **Um zu tun, was du von der App verlangst:** Seiten öffnen, Videos finden und abspielen, sie an deinen Fernseher senden, Werbung blockieren. Nach der DSGVO ist das die Erfüllung des Nutzungsvertrags mit dir (Art. 6 Abs. 1 lit. b).
- **Damit die App funktioniert und sicher bleibt:** das Herunterladen der Filterlisten, die Diagnose von Google für seine Cast-Software, die Sicherheitsprotokolle von GitHub für diese Website. Nach der DSGVO ist das unser berechtigtes Interesse an einem funktionierenden und sicheren Produkt (Art. 6 Abs. 1 lit. f).
- **Um dir zu antworten:** deine E-Mails, gestützt auf deine Anfrage (Art. 6 Abs. 1 lit. b) und unser berechtigtes Interesse, Support zu leisten (Art. 6 Abs. 1 lit. f).

Daten werden auf deinem Gerät nur so weit gespeichert und dort gelesen, wie es für die Funktionen nötig ist, die du verwendest. Nach Schweizer Recht bearbeiten wir Personendaten nach den Grundsätzen des DSG: nur für die hier genannten Zwecke und nicht mehr, als diese erfordern.

Wir verkaufen keine Daten, zeigen keine Werbung, erstellen keine Profile und treffen keine automatisierten Entscheidungen über dich.

## 5. Andere Länder {#transfers}

Wir selbst senden deine Daten nirgendwohin. Die in Abschnitt 3 genannten Empfänger befinden sich in diesen Ländern:

- **USA:** Google LLC, GitHub, Inc. und Cloudflare, Inc. Google und GitHub geben an, nach dem Swiss-U.S. und dem EU-U.S. Data Privacy Framework zertifiziert zu sein; die Schweiz und die EU anerkennen den Schutz bei zertifizierten Unternehmen als angemessen. Wo das nicht gilt, werden die Daten übermittelt, weil sie für eine von dir verlangte Funktion nötig sind (Art. 17 Abs. 1 lit. b DSG; Art. 49 Abs. 1 lit. b DSGVO).
- **Deutschland** (eyeo GmbH) und **Irland** (Google Ireland Limited), die nach Schweizer Recht einen angemessenen Datenschutz haben und die DSGVO anwenden.
- **Websites, die du öffnest,** können überall auf der Welt sein. Du wählst sie aus.

## 6. Wie lange Daten aufbewahrt werden {#retention}

- **Auf deinem Gerät:** bis du sie löschst, im Rahmen der Obergrenzen in Abschnitt 2. **Verlauf → Löschen** löscht Seiten und Videos; auch einzelne Einträge lassen sich löschen. Das Schliessen eines privaten Tabs löscht dessen Daten. Wenn du die App löschst, wird alles gelöscht, was sie gespeichert hat, auch die Cookies. Auf dem Apple TV entfernt das Löschen der App die Verbindungen.
- **Deine E-Mails an uns:** bis dein Anliegen erledigt ist, höchstens 12 Monate nach unserer letzten Antwort.
- **Google, die Listen-Server, GitHub und die besuchten Websites** bewahren ihre Daten so lange auf, wie es ihre eigenen Erklärungen vorsehen. eyeo nennt 30 Tage für Download-Protokolle.

## 7. Deine Rechte {#rights}

Du kannst von uns Auskunft darüber verlangen, ob wir Daten über dich bearbeiten, und eine Kopie davon erhalten; sie berichtigen oder löschen lassen; ihre Bearbeitung einschränken lassen oder ihr widersprechen; und Daten, die du uns gegeben hast, in einem gängigen Format erhalten. Nach der DSGVO kannst du ausserdem eine Einwilligung widerrufen, wo eine Bearbeitung darauf beruht. Schreib an die Adresse in Abschnitt 1. Wir antworten kostenlos, in der Regel innert 30 Tagen.

Bitte beachte, was wir können und was nicht: Die einzigen Personendaten, die wir selbst haben, sind deine E-Mails an uns. Deine Browserdaten liegen auf deinem Gerät, wo du selbst darüber bestimmst (Abschnitt 6). Für Daten bei Google, den Listen-Servern oder einer Website wende dich an diese.

## 8. Aufsichtsbehörden {#authorities}

- **Schweiz:** Eidgenössischer Datenschutz- und Öffentlichkeitsbeauftragter (EDÖB), Feldeggweg 1, 3003 Bern, [edoeb.admin.ch](https://www.edoeb.admin.ch/de). Dort kannst du einen mutmasslichen Verstoss melden.
- **EU und EWR:** Du hast das Recht, bei der Datenschutzbehörde des Landes, in dem du wohnst oder arbeitest, Beschwerde einzulegen. Die Behörden sind auf [edpb.europa.eu](https://www.edpb.europa.eu/about-edpb/about-edpb/members_de) aufgeführt.

## 9. Kinder {#children}

Caster Show ist ein allgemeiner Webbrowser und richtet sich nicht an Kinder. Die App gibt freien Zugang zum Web und hat deshalb im App Store eine hohe Altersfreigabe. Wir erheben nicht wissentlich Daten über Kinder.

## 10. Sicherheit {#security}

Die Verbindung zwischen iPhone und Apple TV wird mit einem einmaligen Code oder QR-Code eingerichtet und ist von da an verschlüsselt. Schlüssel liegen im Schlüsselbund. Dateien mit dem Verlauf sind durch die Verschlüsselung des Geräts geschützt. Protokolle enthalten nie Cookies, Schlüssel oder vollständige Adressen.

## 11. Android und Google TV {#android}

Alles oben Gesagte gilt auch für die Apps für Android-Handys, Android-Tablets und Google TV. Wo vom iPhone die Rede ist, ist dein Handy oder Tablet gemeint; wo von der App auf dem Apple TV die Rede ist, die App auf Google TV. Das ist anders:

- **Die Cast-Software von Google.** Die App für Android-Handys und -Tablets enthält das Cast SDK von Google für Android. Laut Google erfasst es Daten über die Interaktion mit Cast-Geräten, über das Gerät und über die App, um Nutzung und Leistung des SDK zu überwachen und Fehler zu finden. Google gibt an, dass diese Daten anonym sind, verschlüsselt übertragen und nur kurz aufbewahrt werden und dass weder der Entwickler noch die Nutzerinnen und Nutzer die Erfassung abschalten oder die Daten löschen lassen können. Die in Abschnitt 3 erwähnte Einstellung, die Analyseprotokolle ausschaltet, gibt es nur auf iPhone und iPad. Die Software startet nur auf Geräten mit Google Play-Diensten. Die App für Google TV enthält sie nicht.
- **Den Code scannen.** Die App hat keinen Zugriff auf die Kamera. Wenn du den Code auf deinem Fernseher scannen willst, öffnet sich der Code-Scanner von Google, ein Teil der Google Play-Dienste, und gibt der App nur den Text des Codes. Laut Google verarbeitet der Scanner das Bild auf dem Gerät und sendet technische Daten für Diagnose und Nutzungsstatistik an Google; dazu kann eine Kennung dieser Installation der App gehören.
- **Webseiten.** Webseiten zeigt Android System WebView an. Um vor gefährlichen Websites zu warnen, kann es Google Safe Browsing verwenden, das Adressen mit Listen bekannter Bedrohungen vergleicht. Wir haben WebView angewiesen, keine eigenen Nutzungsstatistiken an Google zu senden.
- **Smart-TVs ohne unsere App (DLNA).** Solange die Liste der Fernseher offen ist, fragt die App in deinem WLAN, welche Fernseher da sind. Der gewählte Fernseher erhält den Titel des Videos und eine Adresse auf deinem Handy, und dein Handy reicht das Video weiter. Diese Verbindung bleibt in deinem Netzwerk und ist nicht verschlüsselt.
- **Gekoppelte Fernseher.** Beim Verbinden teilt die App dem Fernseher den in Android eingestellten Namen deines Handys, eine zufällige Kennung und die Version der App mit; dieser erste Austausch ist nicht verschlüsselt. Alles, was das Video betrifft, wird danach verschlüsselt übertragen, wie in Abschnitt 3 beschrieben.
- **Die Uhrzeit.** Bei manchen Livestreams fragt der Player den Zeitserver von Google (`time.android.com`) nach der genauen Zeit. Der Server erhält deine IP-Adresse.
- **Wo Daten liegen.** Die Schlüssel gekoppelter Fernseher und Handys sind mit einem Schlüssel aus dem Android Keystore verschlüsselt. Die Daten der App sind nicht Teil der Android-Sicherung und werden nicht auf ein neues Gerät übertragen. Wenn du die App deinstallierst, werden sie gelöscht.
- **Google Play.** Du beziehst die Apps aus Google Play; dafür gilt die Datenschutzerklärung von Google. Wenn du auf deinem Gerät zugestimmt hast, Nutzungs- und Diagnosedaten zu teilen, gibt uns Google Absturzberichte und Statistiken in einer Form, die dich nicht identifiziert. Einen anderen Absturz- oder Analysedienst verwenden wir nicht.

## 12. Änderungen {#changes}

Wenn sich die App oder das Recht ändert, passen wir diese Erklärung und das Datum oben an. Die aktuelle Fassung steht immer auf dieser Seite.
