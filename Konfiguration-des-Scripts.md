Bei dem eigentlichen Script zum abrufen der Wetter-Warnungen handelt es sich um die Datei ```getWetterWarnung.php```. Das Script selber wird gesteuert über die ```config.local.php``` Datei. Um diese Datei anzulegen, kopieren Sie bitte [config.sample.php](config.sample.php) und nennen die neue Datei ```config.local.php```.

Konfigurations-Parameter:

* [Pflicht-Angaben in der Konfigurationsdatei](#pflicht-angaben-in-der-konfigurationsdatei)
* [Konfiguration der <em>optionalen</em> Logging/Error-Reporting Funktion](#konfiguration-der-optionalen-loggingerror-reporting-funktion)
* [_(NEU)_ Konfiguration der optionalen MySQL-Archiv Funktion](#neu-konfiguration-der-optionalen-mysql-archiv-funktion)
* [<em>(NEU)</em> Konfiguration der <em>optionalen</em> Action -Funktion](#neu-konfiguration-der-optionalen-action--funktion)

### Pflicht-Angaben in der Konfigurationsdatei

1. **(ÄNDERUNG)** Der erste Konfigurationsparameter steuert den Zugriff auf den DWD OpenData Server. Standardmäßig wird eine aktive FTP Verbindung aufgebaut. Sollte die Verbindungsaufbau oder der Download der Warndatei fehlschlagen bzw. aufhängen, kann eventuell das aktivieren des Passiv-Modus notwendig sein.

    ```php
    // Für passive FTP Verbindung aktivieren (falls FTP Transfer fehlschlägt)
    $unwetterConfig["ftpmode"]["passiv"] = true;
    ```

2. **(ÄNDERUNG)** Der folgende Parameter ist die Angabe für die Gemeinde bzw. Stadt oder Landkreis, für welche die Wetterwarnungen ermittelt werden sollen.

    Die ```warnCellId``` ist dabei die Nummer, welche im vorherigen Schritt ermittelt wurde. Der ```stateShort``` beinhaltet den ebenfalls ermittelten Bundesland-Code.

    ```php
        // Array mit den zu verarbeiteten Landkreisen
        // - siehe Erklärung in: README.md
        // - Beispiel: Stadt Karlsruhe (WarnCellID 808212000)
        $unwetterConfig["WarnCells"] = [
            [ "warnCellId" => 808212000, "stateShort" => "BW" ]
        ];
    ```

3. Speicherpfad für die JSON Datei mit den Wetterwarnung-Daten:

    ```php
        // Speicherpfad für JSON Datei mit den aktuellen Wetterwarnungen
        $unwetterConfig["localJsonWarnfile"]= "/pfad/zur/wetterwarnung.json";
    ```

    Der angegebene Pfad sollte - je nach Art der Verwendung der Wetterwarnungen - innerhalb eines vom Webserver zugänglichen Ordner sich befinden.

4. Speicherpfade für die vom DWD Server heruntergeladenen Wetterwarnung-Dateien:

    ```php
        // Speicherordner für die Orginal Wetterwarnungen vom DWD
        $unwetterConfig["localFolder"] = "/pfad/zum/speicherordner/fuer/wetterWarnungen";
    ```

    Bei *localFolder* handelt es sich um den Pfad, der die aktuellste Datei mit Wetterwarnungen beinhaltet, welche vom DWD FTP Server heruntergeladen wurde. Die alten Wetterwarnungen werden automatisch durch das Script in diesem gelöscht.

> **Hinweis:** Die bei 3 und 4 angegebenen Speicher-Pfade müssen auf Ihrem System bereits existieren, da es ansonsten zu einer Fehlermeldung beim ausführen des Scripts kommt.

### Konfiguration der *optionalen* Logging/Error-Reporting Funktion

Das Wetterwarnung Download-Script bietet die Möglichkeit im Fehlerfall den Benutzer zu informieren. Hierzu steht das Logging in eine Textdatei als auch das versenden einer E-Mail zur Wahl.

1. Logging in eine Text-Datei:
    Hierfür kommentieren Sie den folgenden Bereich in der Konfigurationsdatei aus und geben eine Log-Datei mit Pfad an

    ```php
        // Fehler in Log-Datei schreiben
        $optFehlerLogfile    = [ "filename" => "/pfad/zur/log/error_log" ];
    ```

2. Im Fehler-Fall den Nutzer per E-Mail informieren
    Als zweite Option besteht die Möglichkeit, sich per E-Mail informieren zu lassen, sobald der Ablauf des Scripts gestört ist. Es gilt zu beachten, dass dies zu vielen E-Mails führen kann. Zusätzlich muss PHP in der Lage sein E-Mails zu versenden.

    Um die Funktion zu aktivieren, müssen die folgenden Zeilen auskommentiert und ausgefüllt werden. Benötigt wird hierfür einmal eine E-Mail Adresse unter dessen Namen das Script seine E-Mails versendet und die E-Mail Adresse des Empfängers der Fehler E-Mails.

    ```php
        // Fehler per E-Mail melden
        $optFehlerMail       = [ "empfaenger" => "deine.email@example.org",
                                 "absender" => "deine.email@example.org" ];
    ```

### *(NEU)* Konfiguration der *optionalen* MySQL-Archiv Funktion

Dieses Script bietet die Möglichkeit alle Wetter-Warnungen in eine MySQL-Datenbank zu archivieren. Hierzu steht eine Archiv-Klasse mit dem Namen  *"ArchiveToMySQL"* im Ordner ```./botLib/blog404de/WetterWarnung/Archive/``` zur Verfügung. Auf Wunsch kann auf Basis dieser Klasse auch eine eigene Implementierung verwendet werden. Hierfür kann unter Punkt 2. der Name *"ArchiveToMySQL"* gegen eine eigenen Klasse getauscht werden.

1. Mit dem folgenden Parameter kann die Archiv-Funktion aktiviert werden. Um die Archiv-Funktion zu aktivieren, ändern sie den Eintrag *false* in *true*.

    ```php
        // Optional: Action-Module ür WetterWarnung aktivieren
        $unwetterConfig["Archive"] = false;
    ```

2. Sollten Sie die mitgelieferte Klasse zur Archivierung in eine MySQL Datenbank verwenden, müssen Sie ausschließlich die Zugangsdaten zum MySQL Server hinterlegen.

    ```php
        // Optional: Konfiguration der Archiv-Klasse
        $unwetterConfig["ArchiveConfig"]["ArchiveToMySQL"] = [
            "host"      => "",
            "username"  => "",
            "password"  => "",
            "database"  => ""
        ];
    ```

    Die angegebene Datenbank muss auf dem MySQL-Server bereits existieren. Mittels der SQL-Datei *doc/table.sql* kann im Anschluss die Datenbank-Tabelle angelegt werden.

    ```bash
    mysql -h {hostname} -u {username} -p {datenbankname} < docs/table.sql
    ```

    Selbstverständlich kann auch phpMyAdmin oder eine andere MySQL-Oberfläche hierfür verwendet werden.

### *(NEU)* Konfiguration der *optionalen* Action -Funktion

Der Wetterwarnung Downloader ist in der Lage bei einer Veränderung der Warnlage automatisch - wie eingangs beschrieben - eine oder mehrere Action auszulösen.

Als Beispiel-Implementierung liegt diesem Script eine Twitter- und eine IFTTT Unterstützung bei.

Um die Action-Unterstützung zu aktivieren, müssen Sie zuerst den nachfolgenden Konfigurationsparameter von *false* auf *true* ändern.

```php
    // Optinal: Action-Funktion für WetterWarnung aktivieren (beiliegend Twitter aka. SendToTwitter)
    $unwetterConfig["Action"] = true;
```