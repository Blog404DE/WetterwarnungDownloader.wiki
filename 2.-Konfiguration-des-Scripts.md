Bei dem eigentlichen Script zum abrufen der Wetter-Warnungen handelt es sich um die Datei ```getWetterWarnung.php```. Das Script selber wird gesteuert über die ```config.local.php``` Datei. Um diese Datei anzulegen, kopieren Sie bitte ```config.sample.php``` und nennen die neue Datei ```config.local.php```.

Konfigurations-Parameter:

* [Pflicht-Angaben in der Konfigurationsdatei](#pflicht-angaben-in-der-konfigurationsdatei)
* [Konfiguration der <em>optionalen</em> Logging/Error-Reporting Funktion](#konfiguration-der-optionalen-loggingerror-reporting-funktion)
* [_(NEU)_ Konfiguration der <em>optionalen</em> MySQL-Archiv Funktion](#neu-konfiguration-der-optionalen-mysql-archiv-funktion)
* [<em>(NEU)</em> Konfiguration der <em>optionalen</em> Action -Funktion](#neu-konfiguration-der-optionalen-action--funktion)
    * [Action Modul <em>SendToTwitter</em>: Unterstützung zum senden von WetterGefahren an ein Twitter-Account](#neu-konfiguration-der-optionalen-action--funktion)
    * [Action Modul <em>SendToIFTTT</em>: Auslösen einer IFTTT-Aktion bei einer neuen WetterGefahr](#action-modul-sendtoifttt-auslösen-einer-ifttt-aktion-bei-einer-neuen-wettergefahr)
    * [Noch ein abschließender Hinweis zu den Action-Klassen](#noch-ein-abschließender-hinweis-zu-den-action-klassen)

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

#### Action Modul *SendToTwitter*: Unterstützung zum senden von WetterGefahren an ein Twitter-Account

Um die Twitter-Unterstützung verwenden zu können, muss zuerst ein bei Twitter eine eigene sogenannte "App" angelegt werden um Zugriff auf die Twitter-API und mittels OAUTH Zugriff auf den eigenen Account zu bekommen.

1. Unter [https://apps.twitter.com](https://apps.twitter.com) über *Sign in* mittels dem Twitter-Account anmelden, unter dem die Tweets versendet werden sollen.
2. Über *Create New App* liegen Sie nun eine neue App an und füllen Sie das Formular wie folgt aus:

    ```
    | Wert          | Erklärung
    | ------------- | --------------------------------------------
    | Name          | Der Name Ihres Bots (frei wählbar)
    | Description   | Beschreibung der App-Funktion (frei wählbar)
    | Webseite      | Ihre Homepage
    | Callback URL  | Dieser Wert muss nicht ausgefüllt werden
    ```

    Im Anschluss müssen Sie die Developer Agreement bestätigen und können danach über *Create your Twitter application* die eigene Twitter-Anwendung anlegen.
3. Um die benötigten Schlüssel zu erzeugen, klicken Sie im Tab-Menü auf *Keys and Access Tokens* und auf der nun angezeigten Seite auf *Create my access token*.

4. Im Anschluss bekommen Sie nun alle notwendigen Keys angezeigt.

    Benötigt werden unter Application Settings die *Consumer Key (API Key)* und *Consumer Secret (API Secret)* für den API Zugriff angezeigt.

    Unter Your Access Token finden sich mit *Access Token* und *Access Token Secret* wiederum die Schlüssel die Sie für den Zugriff auf Ihren Twitter-Account benötigt werden.

    ***Halten Sie die Schlüssel auf jeden Fall geheim!***

Mit den Keys und Secrets können Sie nun die Twitter-Action in der ```config.local.php``` des Wetterwarnung Downloader konfigurieren. Hierfür sind folgende Konfigurationsparameter zuständig:

2.	Bei aktivierter Action-Funktion muss der Name der Action-Klasse und die für die Klasse benötigten Konfigrationsparameter angegeben werden. Die Twitter-Action Klasse befindet sich in [./botLib/blog404de/WetterWarnung/Action/SendToTwitter.php](/botLib/blog404de/WetterWarnung/Action/SendToTwitter.php) und kann als Referenz für eine eigene Implementierung verwendet werden.

3. Bei Verwendung der Twitter-Action müssen Sie noch das Action entsprechend auskommentieren und konfigurieren. Hierfür sind folgende Konfigurationsparameter zuständig:

        ```php
        $unwetterConfig["ActionConfig"]["SendToTwitter"] = [
            "consumerKey"       => "FqfEXB8s71M3eqbA2G6ZHqpPN",
            "consumerSecret"    => "Vnj58AjIBQpjonLl492YuHIYe7enhvwUM88olHNNGtRTiq4A6e",
            "oauthToken"        => "476939176-KKeRHY3I6VsqLFGJlRl4VgavQhKBWjL7PN8LPyRX",
            "oauthTokenSecret"  => "aDQPNlXaG4u0g9lP9cAj1ybjYu0RqHkNmcd455dmtBn5Y",
            "TweetPlace"        => "12345 Musterstadt, Deutschland",
            "MessagePrefix"     => "Vorsicht:",
            "MessagePostfix"    => "Mustertext",
            "ignoreForceUpdate"	=> false
        ];
        ```
3. * Der erste Parameter *["SendToTwitter"]* legt fest, dass Sie die SendToTwitter-Klasse verwenden möchten und die nachfolgenden Konfigurationsparameter für diese spezielle Klasse verwendet werden sollen.

    * Den *consumerKey*, *consumerSecret* können Sie direkt vom vorherigen Schritt übernehmen. Bei *oauthToken* und *oauthTokenSecret* handelt es sich wiederum um die Access-Tokens aus dem vorherigen Schritt. Keine Angst, die hier beispielhaft angefügten Tokens sind nicht gültig ;-)

    * Bei *TwitterPlace* handelt es sich um den Standort, der unterhalb jeder Twitter-Nachricht angezeigt werden soll. Damit dieser ermittelt werden kann, verwenden Sie bitte das hier beispielhaft angegebene Format, da hierüber die Twitter-interne PlaceID ermittelt wird und das ermitteln sonst unter umständen fehlschlägt oder ein falsches Ergebnis liefert.

    * Über *MessagePrefix* und *MessagePostfix* können Sie angeben, welcher Text vor- und nach der Wetterwarnung erscheinen soll.

    * Der letzte Parameter *ignoreForceUpdate* ist insbesondere dann wichtig, sofern Sie mehrere "Action"-Klassen aktiviert haben. Normalerweise wird eine Action-Modul erst dann ausgeführt, sobald es zu einer neuen Warnlage kommt. Mit dem Start-Parameter "--force" bzw. "-f" kann man diese Prüfung umgehen und festlegen, dass auf jeden Fall die Ausführung des Action-Moduls stattfinden soll.

        Für einzelne "Action"-Klassen möchte man die erzwungene Ausführung eventuell unterbinden, da man auf keinen Fall mehrfach über eine Warnlage informiert werden möchte. Lässt man sich zum Beispiel über ITFFF per Push-Nachricht oder SMS informieren und möchte gleichzeitig ein Tweet absetzen, so möchte man unter gewissen umständen, dass auf jeden Fall einmal in der Stunde eine Twitter-Nachricht abgesetzt wird, aber auf keinen Fall die Push-Nachricht mehrfach versendet wird.

        Hierfür kann man nun mittels *ignoreForceUpdate* festlegen, dass auf keinen Fall ein weiterer Versand erzwingen werden kann. Stellt man den Parameter von *false* auf *true*, dann wird jegliches "--force"-Kommando ignoriert.

#### Action Modul *SendToIFTTT*: Auslösen einer IFTTT-Aktion bei einer neuen WetterGefahr

Beim zweiten Action-Modul handelt es sich um die Unterstützung des besonders unter den Makern bekannte Internetdienst [IFTTT](http://www.ifttt.com). Dieser Dienst bietet die Möglichkeit bestimmte benutzerdefinierte Aktionen auszuführen, nachdem diesem eine Wetterwarnung gemeldet wurde. Ausgelöst kann unter anderem eine Push-Nachricht (z.B. via [Pushover](https://www.pushover.net/) oder der Versand einer SMS via IFTTT direkt.

Um die IFTTT-Unterstützung nutzen zu können, müssen - ähnlich bei der Twitter-Unterstützung - einige Vorbereitungen getroffen werden. Hierzu gehört das anlegen eines Accounts als auch das einrichten eines "Applets". Die Schritte hierfür sind relativ einfach.

1. Zuerst müssen Sie sich auf [http://www.ifttt.com](http://www.ifttt.com) einen Account anlegen, indem Sie auf "Sign Up" klicken und die angezeigten Schritte durchführen. *Hinweis:* Sie müssen keinen der angebotenen Login-Provider verwenden. Etwas versteckt am Ende der angezeigten Liste findet sich "Or use your password to sign up or sign in".

2. Nach der erfolgreichen Anmeldung müssen Sie ein eigenes Applet anlegen über den Menüpunkt "My Applets" / "New Applet".

3. Auf der nachfolgenden Seite klicken Sie auf das blaue ```+this``` um das neue Applet zu konfigurieren.

4. Im Anschluss wird Ihnen ein Assistent angezeigt der mittels mehrere Schritte alle benötigten Parameter abfragt:

    1. Step 1: Nun suchen Sie über das Suchformular nach dem Service "Webhooks" und wählen dieses mit einem Klick darauf aus. Im Anschluss wird ihnen "Recieve a web request" als einziger Zur Auswahl stehender Trigger angezeigt.
    2. Step 2: Im Anschluss wird Ihnen der Trigger erklärt und es werden ein paar Konfigurationsparameter abfragt. Bei ```Event Name``` geben Sie einen Namen an, auf den die Aktion hören soll (Buchstaben/Zahlen/_ sind erlaubt / z.B. getWetterWarnung). Dieser Parameter wird später für die Konfiguration des WetterWarnung-Downloads benötigt.

5. Nachdem der Auslöser einer Aktion definiert ist, muss nun die Aktion selber ausgewählt werden. Hierzu klicken Sie auf das nun erscheinende "+that". In diesem Beispiel wird der Versand einer SMS gewählt, wobei Sie bei der ersten Nutzung der SMS-Unterstützung von IFTTT einmal Ihre SMS-Nummer registrieren müssen (ein Assistent für Sie automatisch durch die Registrierung/Bestätigung der SMS Nummer).

    1. Step 4: Wählen Sie die gewünschte Aktion (z.B. SMS) und bestätigen Sie die Wahl mit einem Klick auf den in in grün gehaltene Erklärungstext.
    2. Step 5: Nun konfigurieren Sie das Aussehen der SMS. Zuerst löschen Sie den vorgegebenen Text und mittels "Add ingredient" können Sie im Anschluss wählen, welcher Bestandteil der Benachrichtung im SMS-Text erscheinen soll.

        Zur Wahl stehen hierbei:

        *EventName:* Der zuvor gewählte EventName (weniger Interessant in einer SMS)
        *Value1:* Kurze Beschreibung der Warnung (identisch mit der Headline der Wetter-Warnung)
        *Value2:* Längere Informationen zur Warnung (Information zum Warngebiet, Art der Warnung und Start-/Endzeitpunkt der Warnung)

        Bitte beachten Sie, dass gerade bei einer SMS die erzeugten Texte länger als die 160 Zeichen sein können. Daher empfiehlt sich maximal *Value1* in Verbindung mit einer SMS zu verwenden. Alternativ können Sie auch anstatt SMS als Aktion auch ein Push-Dienst wie Pushover wählen, der keinerlei Längenbeschränkung beim Text besetzt.

    3. Step 6: Die angezeigte Darstellung des erstellten IFTTT-Ablaufs mit "Finish" bestätigen.

> Selbstverständlich können verschiedene Aktionen bei IFTTT ausgewählt werden. Abhängig von der gewählten Aktion, sind die Konfigurationsschritte etwas
> unterschiedlich. Wobei das Prinzip allerdings immer identisch ist - insbesondere bei der Wahl des Aussehens des Benachrichtungstextes.

6. Nachdem Sie bereits ein Applet angelegt haben, benötigen Sie noch ein Zugangs-Schlüssel um den angelegten Webhook ausführen zu können. Dieser dient dazu, dass Sie und nur Sie eine Nachricht absetzen können. Hierzu rufen Sie am einfachsten nochmals MyApplets auf und klicken auf das neu angelegte Applet. Etwas überhalb dem angezeigten Applet ist ein Link mit dem Namen [Webhook](https://ifttt.com/maker_webhooks), über den man die benötigten Informationen erhalten kann.

7. Im Anschluss werden alle Applets dargestellt, welche Webhooks als Auslöser haben. Hier klicken Sie bitte rechts/oben auf "Settings".

8. Auf der Settings-Seite bekommen Sie nun eine URL im Stil von  *https://maker.ifttt.com/use/J335GAd46fv40vxjnI5VW* angezeigt. Der letzte Teil nach dem "use/" ist der für die Konfigurationsdatei benötigte Zugriffs-Schlüssel.

***Halten Sie die Schlüssel auf jeden Fall geheim!***

Mit dem Zugriffs-Schlüssel und dem festgelegten Event-Name können Sie nun die IFTTT-Action in der ```config.local.php``` des Wetterwarnung Downloader konfigurieren. Hierfür sind folgende Konfigurationsparameter zuständig:

1. Bei aktivierter Action-Funktion muss der Name der Action-Klasse und die für die Klasse benötigten Konfigurationsparameter angegeben werden. Die IFTTT-Action Klasse befindet sich in [./botLib/blog404de/WetterWarnung/Action/SendToIFTTT.php](/botLib/blog404de/WetterWarnung/Action/SendToIFTTT.php) und kann als Referenz für eine eigene Implementierung verwendet werden.

2. Bei Verwendung der IFTTT-Action müssen Sie noch das Action entsprechend auskommentieren und konfigurieren. Hierfür sind folgende Konfigurationsparameter zuständig:

    ```php
    $unwetterConfig["ActionConfig"]["SendToITFFF"] = [
        "apiKey"		=> "50f2c3cf1303548161efced97f3fdafd",
        "eventName"		=> "getWetterWarnung",
        "MessagePrefix"	=> "Vorsicht:",
        "MessagePostfix"	=> "Mustertext",
        "ignoreForceUpdate" => false
    ];
    ```

    * Der erste Parameter *["SendToITFFF"]* legt fest, dass Sie die SendToITFFF-Klasse verwenden möchten und die nachfolgenden Konfigurationsparameter für diese spezielle Klasse verwendet werden sollen.

    * Den *apiKey* können Sie direkt vom vorherigen Schritt übernehmen. Es handelt sich hierbei um den im ersten Schritt ermittelten Zugriffs-Schlüssel. Keine Angst, die hier beispielhaft angefügten Tokens sind nicht gültig ;-)

    * Bei *eventName* handelt es sich um den ebenfalls im letzten Schritt den für den WebHook zugeordneten Event-Namen.

    * Die Parameter  *MessagePrefix*, *MessagePostfix* und *ignoreForceUpdate* sind identisch zu der Erklärung im vorherigen Abschnitt für das ```SendToTwitter```-Action Modul.

#### Noch ein abschließender Hinweis zu den Action-Klassen

> Das Script führt eine Action erst dann aus, sobald sich die Warnlage ändert. Hierzu werden die ermittelten Wetterwarnungen mit dem gespeicherten letzten Stand verglichen (über ein eindeutiger *Identifier* des DWD).
>
> Möchte man das ausführen der Action erzwingen, kann das Script mittels ```./getWetterWarnung.php -f``` aufgerufen werden.
>
> Es besteht im übrigen die Möglichkeit, mehrere Action-Module zu verwenden. Hierzu muss einfach das Array ```$unwetterConfig["ActionConfig"]``` entsprechend um ein weiteren Eintrag erweitert werden, wobei der zusätzliche Eintrag den Namen der zu verwendeten Action-Klasse haben muss.