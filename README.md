# NFC-Seriennummern (UID) direkt in Google Sheets scannen

Eine schlanke Web-App auf Basis der **Web NFC API**, mit der sich die eindeutigen Hardware-Seriennummern (UID) von NFC-Tags direkt über Google Chrome (Android) auslesen und automatisch in ein Google Sheet übertragen lassen – ganz ohne zusätzliche Smartphone-App.

## Funktionsumfang

* **App-freies Scannen:** Nutzt die integrierte Web-NFC-Schnittstelle von Google Chrome auf Android-Geräten (z. B. Google Pixel).

* **Passives Auslesen:** Liest die Hardware-Seriennummer (`serialNumber`) beliebiger kompatibler NFC-Tags aus, ohne Daten auf den Tag schreiben zu müssen.

* **Flexible Ziel-Tabelle:** Die Google-Apps-Script-URL wird nicht fest im Quellcode hinterlegt, sondern direkt auf der Webseite eingegeben und lokal im Browser (`localStorage`) gespeichert. So bleibt deine persönliche Tabelle privat und du kannst jederzeit zwischen verschiedenen Google Sheets wechseln.

* **Live-Protokoll:** Zeigt die zuletzt gescannten Seriennummern samt Uhrzeit direkt auf der Webseite an.

## Voraussetzungen

* **Endgerät:** Android-Smartphone mit NFC-Chip (NFC muss in den Systemeinstellungen aktiviert sein).

* **Browser:** Google Chrome für Android (Web NFC wird auf iOS und in Desktop-Browsern nicht unterstützt).

* **Google-Konto:** Für Google Sheets und Google Apps Script.

* **Hosting:** Die `index.html` muss über HTTPS ausgeliefert werden (z. B. kostenlos über **GitHub Pages**), da Web NFC aus Sicherheitsgründen HTTPS und ein Top-Level-Browserfenster voraussetzt.

## Schritt 1: Google Sheet vorbereiten

1. Öffne [Google Sheets](https://sheets.google.com) und erstelle eine neue Tabelle.

2. Benenne die Spalten in der ersten Zeile wie folgt:

   * **Zelle A1:** `Zeitstempel`

   * **Zelle B1:** `NFC-UID`

## Schritt 2: Google Apps Script einrichten

Damit die Webseite Daten in deine Tabelle schreiben darf, richtest du einen kleinen Webhook-Empfänger ein:

1. Klicke in deinem Google Sheet oben im Menü auf **Erweiterungen** → **Apps Script**.

2. Lösche den vorhandenen Beispielcode (`myFunction`) im Editor und füge folgenden Code ein:

```
function doPost(e) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  const data = JSON.parse(e.postData.contents);
  sheet.appendRow([new Date(), data.uid || 'UNBEKANNT']);
  return ContentService.createTextOutput('OK').setMimeType(ContentService.MimeType.TEXT);
}

```

3. Klicke oben auf das **Speichern-Symbol** (Diskette).

4. Klicke rechts oben auf **Bereitstellen** → **Neue Bereitstellung**.

5. Klicke links neben *Typ auswählen* auf das Zahnrad-Symbol und wähle **Web-App**.

6. Nimm folgende Einstellungen vor:

   * **Beschreibung:** z. B. `NFC Webhook`

   * **Ausführen als:** `Ich` (deine E-Mail-Adresse)

   * **Wer hat Zugriff:** `Jeder`

7. Klicke auf **Bereitstellen**.

8. Bestätige die Google-Berechtigungsabfrage *(falls die Warnung „Diese App wurde von Google nicht geprüft“ erscheint: auf **Erweitert** → **Auf „...“ (unbekannt) gehen** → **Zulassen** klicken)*.

9. Kopiere die angezeigte **Web-App-URL** (sie beginnt mit `https://script.google.com/macros/s/...` und endet auf `/exec`).

## Schritt 3: Webseite nutzen

1. Öffne die gehostete GitHub-Pages-URL (https://fritzef.github.io/nfc-scanner) in **Google Chrome** auf deinem Android-Smartphone.

2. Füge deine kopierte Google-Apps-Script-URL (`/exec`) in das Eingabefeld **Google Apps Script URL** ein. *(Die URL wird automatisch lokal in deinem Browser gespeichert.)*

3. Tippe auf **NFC-Scanner starten** und bestätige die Chrome-Berechtigungsabfrage für NFC mit **Zulassen**.

4. Halte deine NFC-Tags nacheinander an die NFC-Antenne deines Smartphones (beim Google Pixel auf der oberen Rückseite knapp unterhalb der Kameraleiste).

5. Nach jedem Scan erscheint die Seriennummer unter **Letzte Scans** und wird innerhalb von 1–2 Sekunden samt Zeitstempel als neue Zeile in deinem Google Sheet eingetragen.

> **Tipp:** Über das Chrome-Menü (**⋮** → **Zum Startbildschirm hinzufügen**) kannst du die Seite wie eine eigenständige App auf deinem Homescreen ablegen.

## Hinweise & Einschränkungen

* **Aktives Fenster erforderlich:** Der Bildschirm des Smartphones muss entsperrt und der Chrome-Tab aktiv im Vordergrund geöffnet sein, damit Web NFC Tags erkennt.

* **Tag-Kompatibilität:** Standard-Tags wie NTAG213, NTAG215, NTAG216 und MIFARE Ultralight werden zuverlässig erkannt. Ältere proprietäre MIFARE-Classic-Karten werden von Android Web NFC nicht auf allen Geräten unterstützt.

* **Sicherheitshinweis:** Da der Apps-Script-Endpunkt für den Empfang der Daten auf *„Jeder“* gestellt ist, solltest du deine `/exec`-URL nicht öffentlich teilen.