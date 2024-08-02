# Deutsch (German)

> Bitte melden Sie Softwareprobleme jeglicher Art.
> Dies hilft, DB-Matcher-v5 zu verbessern und weiterzuentwickeln.
> Klicken Sie zum Melden eines softwarebedingten Problems [hier](https://github.com/FaolanBig/DB-Matcher-v5/issues/new).

## Manual

### `recovery menu`
> ℹ️ Drücken Sie die `ESC`-Taste beim Starten von DB-Matcher-v5, um in das `recovery menu` zu gelangen.

#### Beschreibung

##### `exit` `~0`

> Hier kann DB-Matcher-v5 aus dem `Recovery Menu` beendet oder neu gestartet werden.

##### `view settings` `~1`
> zeigt die aktuelle Konfiguration von DB-Matcher-v5 an. Falls das Programm noch nicht konfiguriert wurde, kann dies [hier](https://github.com/FaolanBig/DB-Matcher-v5/wiki/Help&Troubleshooting#run-launcher-for-editing-settings) getan werden

##### `run launcher for editing settings` `~2`
> Es wird ein interaktiver Dialog gestartet, mit welchem ALLE Einstellungen aktualisiert werden.

> ℹ️ ON/OFF-Einstellungen können mit JA `y` oder NEIN `n` gesetzt werden.

* `automatically use settings file instead of user dialog (y/n):` (empfohlen: `y`)
  * `y` ▶️ beim Starten von DB-Matcher-v5 wird die manuelle Konfiguration übersprungen und stattdessen die Einstellungen verwendet, welche [hier](https://github.com/FaolanBig/DB-Matcher-v5/wiki/Help&Troubleshooting#run-launcher-for-editing-settings) gerade gesetzt werden. Praktisch, wenn häufig die gleichen Einstellungen verwendet werden. Spart Zeit bei wiederholtem Einsatz von DB-Matcher-v5.
  * `n` ▶️ die Einstellungen müssen bei JEDEM Start von DB-Matcher-v5 neu gesetzt werden. Praktisch, wenn häufig unterschiedliche Einstellungen benötigt werden. Zeitaufwendiger.

* `use big logo at startUp (y/n):` (empfohlen: `y`)
  * `y` ▶️ Das blaue Banner von DB-Matcher-v5 wird beim Start im Terminal geladen und angezeigt.
  * `n` ▶️ Das klassische Menü-Band von DB-Matcher-v5 wird angezeigt. Aktivieren, wenn Darstellungsprobleme beim Banner auftreten.

* `skip data file setup at startUp (y/n):` (empfohlen: `y`)
  * `y` ▶️ Der Dialog zum Erstellen eines `Data Files` wird beim Starten von DB-Matcher-v5 übersprungen. Das `Data File` kann jederzeit im [Recovery Menu](https://github.com/FaolanBig/DB-Matcher-v5/wiki/Help&Troubleshooting#recovery-menu) unter [launch data file agent](https://github.com/FaolanBig/DB-Matcher-v5/wiki/Help&Troubleshooting#launch-data-file-agent-4) konfiguriert werden. Spart Zeit. Praktisch, wenn entweder kein `Data File` oder mehrmals das gleiche benötigt wird.
  * `n` ▶️ Bei JEDEM Start von DB-Matcher-v5 wird gefragt, ob eine `Data File` erstellt oder das bestehende gelöscht werden soll. Praktisch, wenn häufig andere `Data File` Konfigurationen verwendet werden. Zeitaufwendiger.
> ℹ️ eine genaue Erklärung des `Data Files` und seiner Verwendung kann [hier](https://github.com/FaolanBig/DB-Matcher-v5/wiki/Help&Troubleshooting#launch-data-file-agent-4) gefunden werden

* `skip ask to use data file (y/n)` (empfohlen: `y`)
  * `y` ▶️ Beim Starten von DB-Matcher-v5 wird nicht gefragt, ob das bestehende `Data File` verwendet werden soll. Falls eines bereits konfiguriert wurde, wird es verwendet. Spart Zeit.
  * `n` ▶️ Bei JEDEM Start von DB-Matcher-v5 wird gefragt, ob das `Data File` verwendet werden soll. Zeitaufwändiger

* `verbose output (y/n)` (empfohlen: `n`)
  * `y` ▶️ Es wird eine ausführliche Prozessanalyse angezeigt, während DB-Matcher-v5 die Datenbanken matched. Führt zu wesentlich längeren Berechnungszeiten. Die verbleibende Zeit, die zur Berechnung noch notwendig ist, wird nicht angezeigt. Nur aktivieren, wenn die Prozesse von DB-Matcher-v5 überprüft werden sollen oder beim Debuggen.
  * `n` ▶️ Während der Berechnung wird nur ein Fortschrittsbalken und die Zeit, die das Berechnen noch in Anspruch nimmt, angezeigt. Führt zu wesentlich kürzeren Berechnungszeiten.

* `always write results (y/n)` (empfohlen: `y`)
  * `y` ▶️ Die Ergebnisse des Matchings werden immer in die Excel-Tabelle geschrieben. 
  * `n` ▶️ Die Ergebnisse des Matchings werden NICHT gespeichert. Nur aktivieren, wenn Nur aktivieren, wenn die Prozesse von DB-Matcher-v5 überprüft werden sollen oder beim Debuggen. Nur sinnvoll in Kombination mit der Aktivierung von `verbose output`.

* `get an auditive feedback when finishing processes (beep) (y/n)`
  * `y` ▶️ Wenn ein Prozess (Vorbereitung, Berechnung, Speichern) beendet wird, wird der Standard-Konsolenwarnton ausgegeben (~beep). Praktisch, wenn größere Datenbanken gematched werden und die Prozesse mehr Zeit in Anspruch nehmen. Lassen Sie DB-Matcher-v5 im Hintergrund arbeiten, so werden Sie auditiv benachrichtigt, wenn die Aufgabe abgeschlossen ist.
  * `n` ▶️ Es wird kein Ton ausgegeben. Praktisch bei schnelleren Berechnungen (~kleinere Datenbanken), häufiger Verwendung (das Piepen kann sonst ein wenig nervig werden) oder wenn DB-Matcher-v5 im Vordergrund läuft.

* `automatically open newly generated excel-file in excel (y/n)` (empfohlen: `y`)
  * `y` ▶️ Nach dem Abschluss der Berechnung wird Excel von DB-Matcher-v5 gestartet und die neue Excel-Tabelle geöffnet. Praktisch, wenn die Ergebnisse direkt verwendet werden sollen.
  * `n` ▶️ Excel wird nach dem Abschluss der Berechnung nicht gestartet und die neue Excel-Tabelle nicht geöffnet. Praktisch, wenn die Ergebnisse nicht direkt verwendet werden sollen.
> ℹ️ Diese Funktion ist nur verfügbar, wenn DB-Matcher-v5 auf Windows 10/11 ausgeführt wird

* `path to excel.exe - enter value (default: C:\Program Files\Microsoft Office\root\Office16\EXCEL.EXE)` (empfohlen: `~leer`)
  * `~leer` ▶️ Wird die Eingabe leer gelassen (nur ENTER gedrückt), wird der `default`-Pfad verwendet, um Excel zu starten. Hier befindet sich Excel meistens. Falls eine Fehlermeldung erscheint, dass Excel.exe nicht gefunden werden konnte, ist eine manuelle Pfadeingabe notwendig.
  * `~Pfad` ▶️ Geben Sie hier den Pfad zu Excel.exe ein. Meistens nur notwendig, wenn bei der Installation von Excel oder Office ein benutzerdefinierter Pfad angegeben wurde.
> ℹ️ Wenn Sie sich nicht sicher sind, lassen Sie die Eingabe leer und drücken Sie nur ENTER.
> ℹ️ Nach der Eingabe (egal ob leer oder nicht) werden Sie aufgefordert, den Pfad zu bestätigen. Überprüfen Sie den Pfad noch einmal. Ist die Eingabe richtig, bestätigen Sie mit `y`, wollen Sie den Pfad zu Excel.exe noch einmal ändern, mit `n`.#

* `continue and save new settings? (y/n):`
  * `y` ▶️ Die neue Konfiguration wird gespeichert und ist von nun an verfügbar. Diese Option überschreibt die vorherige Konfiguration. DB-Matcher-v5 muss nun neu gestartet werden.
  * `n` ▶️ Die Konfiguration wird abgebrochen und Sie gelangen zurück in das [Recovery Menu](https://github.com/FaolanBig/DB-Matcher-v5/wiki/Help&Troubleshooting#recovery-menu).

##### `edit setting file manually` `~3`
> Es wird ein externer Texteditor geöffnet, mit welchem die Einstellungen direkt bearbeitet werden können (Windows: `Editor`; Linux: `Nano`). Nach dem externen Bearbeiten der Einstellungen muss DB-Matcher-v5 neu gestartet werden.

##### `launch data file agent` `~4`
> ℹ️ Das `Data File` ist ein Feature, mit dem bekannte Übereinstimmungen in den Datenbanken in die Berechnung mit einbezogen werden können.
>> Beispiel: `data file`: `BOS` ---> `AWT` ▶️ `BOS.123456` == `AWT.1234565` (LD-Value: `0`)

* `Create DATA file (y/n):`
  * `y` ▶️ Startet die Konfiguration des `Data File`
  * `n` ▶️ Verlässt den [Data File Agent](https://github.com/FaolanBig/DB-Matcher-v5/wiki/Help&Troubleshooting#launch-data-file-agent-4) und bringt Sie zurück in das [Recovery Menu](https://github.com/FaolanBig/DB-Matcher-v5/wiki/Help&Troubleshooting#recovery-menu).

* `Eingabe der bekannten Übereinstimmungen`
  * `Eingabe primär:` ▶️ Eingabe des ersten Partners (z.B. `BOS`)
  * `Eingabe sekundär:` ▶️ Eingabe des zweiten Partners (z.B. `AWT`)

> ℹ️ Verlassen Sie den `Data File Mode` jederzeit, indem Sie `DIREXIT` anstelle von `Eingabe primär:` oder `Eingabe sekundär:` eingeben und mit ENTER bestätigen. DB-Matcher-v5 muss nun neu gestartet werden. Nach dem Neustart ist das `data file` für die Verwendung bereit.
> ℹ️ Zum Anzeigen oder Löschen des aktuell konfigurierten `data file`, starten Sie den [Recovery Agent](https://github.com/FaolanBig/DB-Matcher-v5/wiki/Help&Troubleshooting#launch-data-file-agent-4) im [Recovery Menu](https://github.com/FaolanBig/DB-Matcher-v5/wiki/Help&Troubleshooting#recovery-menu).

# English

> Please report software problems of any kind.
> This helps to improve and further develop DB-Matcher-v5.
> To report a software-related problem, click [here](https://github.com/FaolanBig/DB-Matcher-v5/issues/new).

## Manual

#### Enter `recovery menu`
> hit `ESC`-key on program startup