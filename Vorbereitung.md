### Vorbereitung:

1. Download des Script-Pakets [https://github.com/Blog404DE/WetterwarnungDownloader/archive/master.zip](https://github.com/Blog404DE/WetterwarnungDownloader/archive/master.zip) und entpacken der ZIP Datei mittels unzip.

2. (optional) Sofern man das Twitter Action-Modul verwenden möchte, wird automatisch eine zusätzliche externe Library für die Twitter-Unterstützung benötigt. Diese Library kann einfach über  *composer* nachgeladen können.

    Falls *composer* noch nicht auf Ihrem System installiert ist, installieren Sie es bitte gemäß der Anleitung unter https://getcomposer.org/download/. Im Anschluss können die Library automatisch geladen werden mittels:

        ```sh
            php composer.phar update --no-dev
        ```

        Hinweis: Composer kann und solle (wie auch dieses Script selber) nicht mit Root-Rechten ausgeführt werden

3. (optional) Download der aktuellsten Liste mit den Warngebieten (WarnCellID) des Deutschen Wetterdienstes
    Um die WarnCellID Liste zusammen mit der Entwickler-Dokumentation zu erhalten ist es notwendig
    das ShellScript *fetchManual.sh* einmalig auszuführen.

    ```sh
    cd docs
    ./fetchManual.sh
    ```

    Nach dem ausführen des Scripts befindet sich zusätzlich eine dbf-Datei (dBase), sowie mehrere PDF- und eine XLS-Datei im aktuellen Verzeichnis. Es handelt sich dabei um verschiedene Anleitungen und eine Liste der Warn-Regionen des DWD.

### WarnCell ID und das dazugehörige Bundesland ermitteln ermitteln

Wichtig für das Script ist zu ermitteln, für welche Kennung die Warnregion besitzt, für welche man die Wetterwarnungen ermitteln möchte. Eine Liste mit Ortschaften befindet sich bereits in [./docs/DWD-COMMUNITY.csv](docs/DWD-COMMUNITY.csv). Die CSV Datei können Sie mittels [LibreOffice](https://de.libreoffice.org/) (empfohlen) oder jedem Texteditor öffnen. Alternativ können Sie sich die Datei auch [hier](docs/DWD-COMMUNITY.csv) in GitHub darstellen lassen.

Sollten Sie im vorherigen Schritt eine neue Version der warnCellID-Datenbank heruntergeladen haben, so können Sie diese neue dBase-Datei ```./docs/DWD-COMMUNITY.dbf``` für die Suche verwenden. Die dBase-Datei kann ebenfalls mittels [LibreOffice](https://de.libreoffice.org/) geöffnet werden.

In beiden Fällen erhalten Sie eine Liste, in der Sie nach Ihrer Gemeinde/Stadt oder Regierungsbezirk suchen können. In der Spalte ```NAME``` befindet sich die Kurzform und in ```TYPED_NAME``` wiederum der voll ausgeschriebene Namen. In der Spalte ```STATE``` wiederum befindet sich die Kurzform des Bundeslandes, in dem sich die Gemeinde/Stadt bzw. der Regierungsbezirk befindet. In der nachfolgenden Tabelle findet sich die jeweils ausgeschriebene Name des Bundeslandes.

| Kürzel	| Bundesland   				  |
| --------- | --------------------------- |
| BB		| Brandenburg				  |
| BL		| Berlin					  |
| BW		| Baden-Württemberg			  |
| BY		| Bayern					  |
| HB		| Bremen					  |
| HE		| Hessen					  |
| HH		| Hamburg					  |
| MV		| Mecklenburg-Vorpommern      |
| NR		| Nordrhein-Westfalen		  |
| NS		| Niedersachsen			      |
| RP		| Rheinland-Pfalz			  |
| SA		| Sachsen-Anhalt			  |
| SH		| Schleswig-Holstein		  |
| SL		| Saarland					  |
| SN		| Sachsen					  |
| TH		| Thüringen					  |
| DE		| Bundesrepublik Deutschland  |

Um die ```WARNCELLID``` zu finden, schaut man in der Spalte ```NAME``` bzw. ```TYPED_NAME``` nach dem Ort oder Region, für welchen man die Wettergefahren
gemeldet bekommen möchte. Bitte beachtet, dass mehrere Ortschaftsnamen (z.B. Forst) in verschiedenen Bundesländern existiert. Daher sollte man unbedingt sicherstellen, den richtigen Eintrag wählen.

Für die Konfigurationsdatei wird im Anschluss der Wert aus der Spalte ```WARNCELLID``` sowie das Länderkürzel aus ```STATE``` benötigt.