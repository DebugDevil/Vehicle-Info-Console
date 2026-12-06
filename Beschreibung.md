# VehicleInfoConsole (vic)

VehicleInfoConsole ist ein Bordcomputer für GTA V, der für ScriptHookVDotNet Enhanced (ScriptHookVDotNet3) entwickelt wurde und sowohl mit GTA V Legacy als auch mit GTA V Enhanced läuft. Der Mod verwaltet mehrere Fahrzeuge dauerhaft: Er hackt abgeschlossene Fahrzeuge, schließt sie auf und zu, entschärft Alarmanlagen, merkt sich Ausstattung, Lackierung, Kennzeichen und Kraftstoffstand und stellt ein Fahrzeug beim nächsten Start an seiner letzten gespeicherten Position wieder her. Während der Fahrt zeigt eine eigene Oberfläche Fahrtenbuch, Zonen, Kraftstoffverbrauch und Fahrzeugdaten an; zusätzlich stehen Parksensoren, Ambientebeleuchtung, Komfortbeleuchtung und eine automatische Türverriegelung bereit. Alle Bedienelemente liegen auf dem Controller, die Oberfläche ist vollständig auf Deutsch.

## Funktionen

- **Fahrzeugschlüssel** – In der Nähe eines Fahrzeugs RB halten und A drücken: Der Mod entschärft die Alarmanlage, schließt auf und spielt die Schlüsselanimation ab. Bei bereits verwalteten Fahrzeugen wechselt dieselbe Kombination zwischen Auf- und Abschließen; ein offenes, noch nicht verwaltetes Fahrzeug wird dabei übernommen und abgeschlossen.
- **Fahrzeugsammlung** – Verwaltete Fahrzeuge bleiben über die Spielsitzung hinaus erhalten. Beim nächsten Spielstart werden gespeicherte Fahrzeuge an ihrer letzten Position neu erzeugt, sobald der Spieler sich nähert. Steht ein Fahrzeug bereits in der Welt – etwa nach einem Skript-Reload oder beim Laden eines Spielstands –, wird es übernommen statt ein zweites Mal gespawnt.
- **Schnellentriegelung** – Handbremse und B (Tastatur: Leertaste + X) entsperren das aktuelle Fahrzeug bei niedriger Geschwindigkeit, ohne die GUI zu öffnen.
- **Fahrzeug entfernen** – Fahrzeuge lassen sich ausschließlich in der GUI unter „Gespeicherte Fahrzeuge“ einzeln oder alle entfernen; das Entfernen aller Fahrzeuge verlangt einen zweiten Druck auf „Alle Fahrzeuge entfernen“, das bis dahin „Löschen bestätigen“ heißt.
- **Fahrtenbuch** – Gesamtstrecke, Gesamtzeit, Fahrtstrecke, Fahrtzeit, Höchst- und Durchschnittsgeschwindigkeit, meistbesuchte und aktuelle Zone sowie Haupt- und Querstraße werden laufend erfasst.
- **Kraftstoffsystem** – Verbrauch richtet sich nach Tankvolumen und Fahrweise; eine Tankanzeige und eine Warnung bei niedrigem Stand sind vorhanden. Elektroautos zeigen statt eines Tankstands „Elektrisch“ an und verbrauchen keinen Kraftstoff. An jeder Tankstelle markiert ein grüner Marker die Zapfsäule. Wer hineinfährt und A drückt, tankt (noch) ohne zusätzliche Animation; der Tank füllt sich während der Anzeige. Bei niedrigem Stand wird die Tankanzeige rot, ein Warnton ertönt und eine Meldung erscheint. Unter 5 Prozent blinkt die Anzeige.
- **Automatische Türverriegelung** – Das Fahrzeug verriegelt beim Losfahren ab einer einstellbaren Geschwindigkeit (10 bis 30).
- **Weggeh-Alarm** – Entfernt sich der Spieler weiter als der eingestellte Abstand (2 bis 6), wird die Alarmanlage scharf geschaltet; optional blinken die Lichter und ein Alarmton ertönt. Ist der Weggeh-Alarm ausgeschaltet, bleibt die Alarmanlage dauerhaft entschärft, auch wenn das Fahrzeug abgeschlossen wird. Optional entriegelt **Auto-Entriegeln** das Fahrzeug beim Zurückkommen automatisch; Auto-Ver- und Auto-Entriegeln ändern den Motorzustand nicht.
- **Tür­markierungen** – Auf Wunsch markieren Pfeile an Fahrzeugen in der Nähe die Fahrer- und Beifahrertür; nachts können sie gedimmt werden.
- **Komfortbeleuchtung** – Beim Verlassen bleibt das Fahrlicht für eine einstellbare Dauer (5 bis 25 Sekunden) eingeschaltet; RB und Steuerkreuz rechts aktivieren sie zusätzlich manuell. Optional gehen die Lichter schon beim Aufschließen für diese Dauer an, damit man das Fahrzeug im Dunkeln findet. Beim Verriegeln bleiben sie aktiv, bis die Zeit abgelaufen ist. Läuft gleichzeitig eine Auf- oder Abschließblinksequenz, bleiben die Scheinwerfer der Komfortbeleuchtung eingeschaltet; nur die Blinker blinken.
- **Komfortsteuerung** – Auf Cabrios öffnet ein gehaltenes RB und Steuerkreuz rechts ein geschlossenes Dach und schließt ein geöffnetes Dach. Dazu kann der Spieler außerhalb des Fahrzeugs sein. Eine Animation und Sound werden abgespielt.
- **Ambientebeleuchtung** – Beim Aufschließen und Einsteigen blendet eine frei wählbare Farbe (Rot, Orange, Gelb, Grün, Cyan, Blau, Magenta) mit einstellbarer Helligkeit und Überblendzeit auf.
- **Parksensoren** – Beim Rangieren warnt ein kurzer Piepton vor Hindernissen hinter dem Fahrzeug; im Nahbereich geht er in einen Dauerton über. Die Messung erkennt auch parkende Fahrzeuge zuverlässig, deren Kollisionshülle hinter dem sichtbaren Stoßfänger liegt. Reichweite und Abstand für den Dauerton lassen sich über `PARKING RANGE` und `PARKING CONTINUOUS DISTANCE` in der INI einstellen.
- **Marker-Editor** – F9 öffnet einen Editor für alle Standorte mit festem Menü am linken Rand: Standort wählen, Teleportieren, neuen Hauptstandort oder neuen Aktions-Marker anlegen, Verschieben als eigener Modus sowie Löschen. Aktions-Marker werden als Zweitkoordinaten automatisch nummeriert und an den ausgewählten Hauptstandort gehängt.
- **Fahrzeugdienste** – Im Modus „Nächste“ findet die Oberfläche die nächste Tankstelle, den nächsten Reparatur-Service, die nächste Werkstatt oder die nächste Waschanlage aus der Standortliste (74 Ziele), zeigt Straße und Gebiet an und setzt eine farbige Route: Grün für Tankstellen (Blip und Marker), Blau für Autoservices, Orange für Werkstätten und Pink für Autowäschen. An allen vier Zielarten pulsiert ein farbiger Ring mit einer vom Boden ausgehenden Lichtsäule. Bei Tankstelle, Autoservice und Autowäsche erscheint im Kegel oben links der Hinweis „Drücke A …“ (Tastatur: Enter); bei Werkstätten dient der Kegel nur der Orientierung. Über `MODERN MARKERS` in der INI lassen sich stattdessen die klassischen, leicht auf und ab schwebenden Bodenkegel einschalten. Autowäsche senkt den Schmutzgrad schrittweise mit Wassernebel, Autoservice repariert; der Fortschritt erscheint als Einblendung, ohne dass der Spieler das Fahrzeug verlassen muss. Tanken, Waschen und Reparieren dauern von 0 auf 100 Prozent jeweils höchstens 12 Sekunden und richten sich nach dem fehlenden Wert. Bei Werkstätten ist der Kegel nur eine Orientierung: Er verschwindet, sobald man in die Werkstatt hineinfährt; dort wird das Fahrzeug wie gewohnt im Spiel angepasst. Im Modus „Alle“ wird kein Wegpunkt gesetzt; stattdessen erscheinen alle Standorte der gewählten Dienstleistung als Blips mit einem gemeinsamen Namen („Tankstelle“, „Reparatur-Service“, „Werkstatt“ bzw. „Waschanlage“), die sich in der Kartenliste wie die Los-Santos-Customs-Blips durchblättern lassen, und die Anzahl steht mittig im Menü (zum Beispiel „10 Tankstellen verfügbar“). Der Modus wird je Dienst getrennt gespeichert; die zuletzt angezeigte Adresse bzw. Verfügbarkeit bleibt nach dem Schließen des Menüs sichtbar, bis ein anderer Dienst oder „Dienst zurücksetzen“ gewählt wird.
- **Testtaste** – F15 setzt den Tank abwechselnd auf 11 und 5 Prozent (nur zum Testen).
- **Gespeicherte Fahrzeuge** – Lackierung samt eigener Lackfarben, Felgen, Aufsätze samt Varianten, Extras, Kennzeichen, Radio, Kraftstoff, Tankvolumen, Elektrostatus und Schmutzgrad werden gespeichert und beim Wiedererscheinen des Fahrzeugs wiederhergestellt. Die Fahrzeugliste zeigt ID, Fahrzeug, Kennzeichen, Kilometerstand, Tank, Zone und Straße; laufende und gespeicherte Fahrzeuge sind ausgeschrieben gekennzeichnet. Jede Konfiguration trägt eine stabile Profil-ID; der Laufzeit-Handle ist nicht Teil der gespeicherten Identität. Doppelte Konfigurationen und alte Dateien werden beim Laden bereinigt.
- **Oberfläche** – Ein eigenes Menü mit Systemeinstellungen, Fahrzeugfunktionen, Fahrzeugdiensten, Steuerung und gespeicherten Fahrzeugen; Animationen, Farbschema und Overlay sind einstellbar. In fremden, nicht gesammelten Fahrzeugen öffnet sich die Oberfläche nicht. Beim ersten Öffnen pro echtem Kalendertag läuft ein kurzer Startbildschirm, danach erscheint das Hauptmenü am oberen Bildschirmrand. Die Tastenbelegung wird am unteren Rand als Spielsymbol eingeblendet und wechselt automatisch zwischen Controller- und Tastatursymbolen. Das Steuerungsmenü ist zweispaltig aufgebaut: links die normalen Funktionen mit „INI neu laden“ an erster Stelle, rechts die Marker-Editor-Funktionen. Der markierte Eintrag wird zusätzlich als nativer GTA-Hilfetext mit den passenden Eingabesymbolen angezeigt.
- **Zeit- und Einheitenanzeige** – Spiel- oder Systemzeit, 12- oder 24-Stunden-Format sowie metrische oder imperiale Einheiten.

## Bedienung

- **RB + Steuerkreuz runter** – Oberfläche öffnen oder schließen (Tastatur: Q + ↓).
- **RB + A** – Fahrzeug aufschließen, abschließen oder hacken; offene Fahrzeuge werden übernommen und abgeschlossen (Tastatur: Q + Umschalt).
- **RB + Steuerkreuz rechts** – Komfortbeleuchtung einschalten; auf Cabrios halten für die Komfortsteuerung (Tastatur: Q + →; Dach öffnen oder schließen).
- **Handbremse + B** – Schnellentriegelung bei niedriger Geschwindigkeit (Tastatur: Leertaste + X).
- **Steuerkreuz** – in der Oberfläche navigieren, **A** bestätigt (Tastatur: Enter), **B** geht eine Ebene zurück (Tastatur: Backspace/Esc). Geöffnet und geschlossen wird die Oberfläche ausschließlich mit RB + Steuerkreuz runter (Tastatur: Q + ↓). Fahrzeuge lassen sich nur in der Oberfläche unter „Gespeicherte Fahrzeuge“ entfernen.

Die vollständige Liste aller Tastenkombinationen und Menüs steht in `info/Tastenbelegung-und-Funktionen.md`.

## Einstellungen

Die Einstellungen werden direkt in der Oberfläche geändert; mit A wird der markierte Wert geändert, mit B wird das Menü verlassen und die INI geschrieben. Fahrzeugbezogene Werte landen zusätzlich in der Fahrzeugdatei.

| Einstellung | Werte | Wirkung |
|---|---|---|
| Zeitformat | 12h / 24h | Darstellung der Uhrzeit |
| Zeitquelle | Spiel / System | Spielzeit oder Systemzeit verwenden |
| Einheiten | Metrisch / Imperial | Kilometer oder Meilen, Liter oder Gallonen |
| Oberflächenfarbe | Gelb, Rot, Lila, Grün, Grau, Braun, Schwarz, Blau, Benutzerdefiniert | Farbschema der Oberfläche |
| Animationen | An / Aus | Animierte Hintergründe der Oberfläche (wirkt nach dem nächsten Start) |
| Overlay | PNG-Dateien aus `overlay/` | Hintergrundgrafik der Oberfläche, sofort umschaltbar (Standard: `vic_overlay.png`) |
| Automatische Verriegelung | An / Aus | Verriegeln beim Losfahren |
| Verriegelung ab Geschwindigkeit | 10, 15, 20, 25, 30 | Geschwindigkeitsschwelle |
| Türmarkierungen | An / Aus | Pfeile an Türen naher Fahrzeuge |
| Markierungen nachts dimmen | An / Aus | Helligkeit der Türmarkierungen bei Nacht |
| Weggeh-Alarm | An / Aus | Alarm beim Entfernen vom Fahrzeug |
| Weggeh-Abstand | 2, 3, 4, 5, 6 | Entfernung bis zum Scharfschalten |
| Auto-Entriegeln | An / Aus | Öffnet ein automatisch verriegeltes Fahrzeug beim Zurückkommen |
| Lichter blinken | An / Aus | Blinkende Lichter beim Alarm (Standard: AUS) |
| Ton abspielen | An / Aus | Hupen und Schließtöne |
| Komfortbeleuchtung | An / Aus | Automatisches Nachleuchten |
| Dauer der Komfortbeleuchtung | 5, 10, 15, 20, 25 | Nachleuchtdauer in Sekunden |
| Parksensoren | An / Aus | Akustische Einparkhilfe |
| Airbags | An / Aus | Airbag-Simulation |
| Türwarnung | An / Aus | Tür-offen-Warnung |
| Blinker | An / Aus | Blinker links/rechts mit automatischer Rückstellung über den Lenkwinkel |
| Abstandssensor | An / Aus | Abstandssensor/Bremsassistent |
| Tempomat | An / Aus | Tempomat deaktivieren oder setzen |
| Ambientebeleuchtung | An / Aus | Beleuchtung beim Aufschließen |
| Einschaltzeit | 5, 10, 15, 20, 30 | Dauer bis zum vollen Aufblenden |
| Farbe | Rot bis Magenta | Farbe der Ambientebeleuchtung |
| Maximale Helligkeit | 10, 25, 50, 75, 100 | Helligkeit in Prozent |
| Überblenden | An / Aus | Weiches Ein- und Ausblenden |
| Überblendzeit | 5, 10, 15, 20, 30 | Dauer des Überblendens |

## Konfiguration (INI)

Beim ersten Start legt der Mod im Skriptordner (üblicherweise `scripts`) den Ordner `VehicleInfoConsole` und darin die Datei `VehicleInfoConsole.ini` an und ergänzt fehlende Schlüssel bei späteren Starts. Der genaue Datenordner wird beim Start als Benachrichtigung angezeigt und steht zusätzlich im Mod-Log. Die Sektionen sind so sortiert, dass `[SETTINGS]` zuerst kommt; danach folgen `[FUEL]` und die auch über die Oberfläche erreichbaren Sektionen alphabetisch. `[CUSTOM UI COLOURS]` und die `[EXCLUDED VEHICLES ...]`-Sektionen stehen ganz unten. Die Reihenfolge lautet `[SETTINGS]`, `[FUEL]`, `[ALARM]`, `[AMBILIGHTS]`, `[DOORS]`, `[GMHL]`, `[PARKING]`, `[SAFETY]`, `[SYSTEM]`, `[CUSTOM UI COLOURS]`, `[EXCLUDED VEHICLES TREVOR]`, `[EXCLUDED VEHICLES FRANKLIN]` und `[EXCLUDED VEHICLES MICHAEL]`. Fehlende Schlüssel werden ergänzt; die Datei wird nach dem Laden und Speichern in diese Reihenfolge gebracht. Die ersten vier Zeilen enthalten Modname und Version, das Erstellungsdatum, das Datum der letzten Ergänzung mit den neu hinzugefügten Schlüsseln sowie einen Hinweis zu Wahrheitswerten. Abschnitte tragen keine Kommentare mehr. Wahrheitswerte dürfen unabhängig von der Schreibweise als `true`/`false`, `1`/`0`, `ja`/`nein`, `an`/`aus`, `on`/`off`, `yes`/`no` geschrieben werden. Unter `[EXCLUDED VEHICLES TREVOR]`, `[EXCLUDED VEHICLES FRANKLIN]` und `[EXCLUDED VEHICLES MICHAEL]` stehen Kennzeichen, die nicht verwaltet werden; weitere Fahrzeuge lassen sich als zusätzliche `VEHICLE`-Zeilen ergänzen. Wichtige Schlüssel:

| Schlüssel | Sektion | Bedeutung |
|---|---|---|
| `UNITS` | `SYSTEM` | `Metric` oder `Imperial`; bleibt nach dem Neustart erhalten |
| `TIME FORMAT` | `SYSTEM` | `Time12` oder `Time24` |
| `TIME SOURCE` | `SYSTEM` | `Game` oder `System` |
| `COLOUR THEME` | `SYSTEM` | Farbschema der Oberfläche (`Yellow`, `Red`, `Purple`, `Green`, `Grey`, `Brown`, `Black`, `Blue`, `Custom`; Standard `Yellow`) |
| `UI ANIMATIONS` | `SYSTEM` | Animationen ein- oder ausschalten |
| `OVERLAY` | `SYSTEM` | Dateiname der Hintergrundgrafik aus `VehicleInfoConsole/overlay/` (Standard `vic_overlay.png`) |
| `AUTO ENGINE` | `SETTINGS` | Motor nach dem Wiedererscheinen starten |
| `SPAWN DISTANCE` | `SETTINGS` | Entfernung zum Wiederherstellen in Metern (Standard 200) |
| `SPAWN RESET` | `SETTINGS` | Fahrzeug beim Wiederherstellen zurücksetzen |
| `OLD XML FILES` | `SETTINGS` | Umgang mit alten Konfigurationsdateien (`Rename`, `Recycle`, `Delete`) |
| `COLLECT NEW VEHICLES` | `SETTINGS` | `false` pausiert die Aufnahme neuer Fahrzeuge |
| `USE INDICATORS` | `SETTINGS` | Blinkerfunktion ein- oder ausschalten (Standard: AUS) |
| `WASH COOLDOWN` | `SETTINGS` | Wartezeit nach Tanken, Waschen oder Reparatur in Sekunden (Standard 60) |
| `WASH MIN DIRT` | `SETTINGS` | Mindest-Schmutzgrad für eine neue Wäsche (Standard 1.0) |
| `MARKER RING HEIGHT` | `SETTINGS` | Höhe/Dicke der Ringgrafik (Standard `0.10`) |
| `MARKER RING POSZ` | `SETTINGS` | Höhe des Rings über dem Boden (Standard `-0.80`) |
| `MARKER CONE HEIGHT` | `SETTINGS` | Länge der Lichtsäule (Standard `2.5`) |
| `MARKER CONE POSZ` | `SETTINGS` | Höhe der Lichtsäule über dem Boden (Standard `-1.80`) |
| `MODERN MARKERS` | `SETTINGS` | `true` für animierte Ringe, `false` für klassische Bodenkegel |
| `SERVICE MODE GAS STATION` | `SETTINGS` | Modus der Tankstellensuche (`Nearest` oder `All`) |
| `SERVICE MODE REPAIR SERVICE` | `SETTINGS` | Modus der Reparatur-Suche (`Nearest` oder `All`) |
| `SERVICE MODE WORKSHOP` | `SETTINGS` | Modus der Werkstatt-Suche (`Nearest` oder `All`) |
| `SERVICE MODE CAR WASH` | `SETTINGS` | Modus der Waschanlagen-Suche (`Nearest` oder `All`) |
| `LAST INTRO DATE` | `SETTINGS` | Datum des zuletzt gezeigten Startbildschirms (intern) |
| `AUTO DOOR LOCK` | `DOORS` | Automatische Verriegelung |
| `AUTO DOOR LOCK SPEED` | `DOORS` | Geschwindigkeitsschwelle (10, 15, 20, 25 oder 30) |
| `DOOR MARKERS` | `DOORS` | Türmarkierungen |
| `DIM NIGHT MARKERS` | `DOORS` | Markierungen nachts dimmen |
| `WALK AWAY ALARM` | `ALARM` | Weggeh-Alarm |
| `WALK AWAY DISTANCE` | `ALARM` | Abstand in Metern (2 bis 6) |
| `AUTO UNLOCK` | `ALARM` | Automatisch verriegeltes Fahrzeug beim Zurückkommen entriegeln (Standard: AUS) |
| `FLASH LIGHTS` | `ALARM` | Lichter blinken (Standard: AUS) |
| `PLAY SOUND` | `ALARM` | Alarm- und Schließtöne |
| `UNLOCK FLASH FIRST` | `ALARM` | Dauer des ersten Blinkers beim Aufschließen in Millisekunden (Standard 250) |
| `UNLOCK FLASH PAUSE` | `ALARM` | Pause zwischen erstem und zweitem Blinker beim Aufschließen in Millisekunden (Standard 150) |
| `UNLOCK FLASH SECOND` | `ALARM` | Dauer des zweiten Blinkers beim Aufschließen in Millisekunden (Standard 250) |
| `AUTO GUIDE ME HOME LIGHTS` | `GMHL` | Komfortbeleuchtung automatisch |
| `GUIDE ME HOME LIGHTS TIME` | `GMHL` | Dauer in Sekunden (5 bis 25) |
| `APPROACH LIGHTS` | `GMHL` | Lichter beim Aufschließen für die Komfortdauer |
| `AMBIENT LIGHTS` | `AMBILIGHTS` | Ambientebeleuchtung |
| `AMBILIGHTS ENTRY TIME` | `AMBILIGHTS` | Dauer bis zum vollen Aufblenden in Sekunden (5 bis 30) |
| `AMBILIGHTS COLOUR` | `AMBILIGHTS` | Farbname (`Red`, `Orange`, `Yellow`, `Green`, `Cyan`, `Blue`, `Magenta`) |
| `AMBILIGHTS MAX LEVEL` | `AMBILIGHTS` | Helligkeit in Prozent (10, 25, 50, 75 oder 100) |
| `AMBILIGHTS BLEND` | `AMBILIGHTS` | Farbwechsel ein- oder ausschalten |
| `AMBILIGHTS BLEND TIME` | `AMBILIGHTS` | Dauer des Farbwechsels in Sekunden (5 bis 30) |
| `PARKING SENSORS` | `PARKING` | Parksensoren |
| `PARKING RANGE` | `PARKING` | Erfassungsweite der Parksensoren in Metern (Standard 1.8; 0.5 bis 4.0) |
| `PARKING CONTINUOUS DISTANCE` | `PARKING` | Abstand in Metern, ab dem der Dauerton beginnt (Standard 0.15; 0.05 bis 1.0) |
| `AIRBAGS` | `SAFETY` | Airbag-Simulation ein- oder ausschalten |
| `DOOR WARNING` | `SAFETY` | Tür-offen-Warnung ein- oder ausschalten (Standard: AUS) |
| `DISTANCE SENSOR` | `SAFETY` | Abstandssensor/Bremsassistent |
| `CRUISE CONTROL` | `SAFETY` | Tempomat (Standard: AN; im Fahrzeug mit A bzw. Enter über 29 km/h; Abschaltung nur über Bremse oder Handbremse, 500 ms Sperrzeit; der Schalter im Sensoren-Menü gibt die Funktion frei oder sperrt sie) |
| `FUEL MULTIPLIER` | `FUEL` | Verbrauchsfaktor |
| `LOW FUEL PERCENT` | `FUEL` | Warnschwelle in Prozent; darunter werden Anzeige und Warnton ausgelöst, unter 5 Prozent blinkt sie |
| `GAUGE COLOUR` | `FUEL` | Farbe der Tankanzeige (Farbname oder `R,G,B`) |
| `DIRT GAUGE COLOUR` | `FUEL` | Farbe des Schmutzbalkens (Standard `LimeGreen`) |
| `CONDITION GAUGE COLOUR` | `FUEL` | Farbe des Zustandsbalkens (Standard `LimeGreen`) |
| `USE SERVICE COLOR` | `FUEL` | Tankanzeige, Schmutz und Zustand in den Farben der Dienst-Marker (Tankstelle, Waschanlage, Reparatur-Service); Warnfarben der Tankanzeige bleiben erhalten (Standard: AN) |
| `SHOW PERCENT` | `FUEL` | Füllstand der Anzeigen in Prozent einblenden |
| `SHOW GAUGE` | `FUEL` | Tankanzeige |
| `SHOW STATUS GAUGE` | `FUEL` | Geteilte Zustands-/Schmutzanzeige ein- oder ausschalten |
| `STATUS GAUGE INTERVAL` | `FUEL` | Wechselintervall zwischen Tank- und Statusanzeige in Sekunden (Standard 10) |
| `BACKGROUND` | `CUSTOM UI COLOURS` | Hintergrundfarbe des benutzerdefinierten Schemas |
| `ANIMATION SHAPES` | `CUSTOM UI COLOURS` | Farbe der Animationselemente |
| `BUTTON BACKGROUND` | `CUSTOM UI COLOURS` | Fläche der Schaltflächen |
| `BUTTON BORDER` | `CUSTOM UI COLOURS` | Rand der Schaltflächen |
| `BUTTON HIGHLIGHT` | `CUSTOM UI COLOURS` | Farbe der ausgewählten Schaltfläche |
| `BUTTON TEXT` | `CUSTOM UI COLOURS` | Textfarbe der Schaltflächen |
| `BUTTON TEXT HIGHLIGHT` | `CUSTOM UI COLOURS` | Textfarbe der ausgewählten Schaltfläche |
| `SYSTEM TEXT` | `CUSTOM UI COLOURS` | Textfarbe der Systemzeilen |
| `VEHICLE` | `EXCLUDED VEHICLES ...` | Kennzeichen, die nicht verfolgt werden |

## Voraussetzungen

- GTA V (Legacy oder Enhanced) auf dem PC.
- ScriptHookV passend zur Spielversion.
- ScriptHookVDotNet Enhanced mit `ScriptHookVDotNet3.dll`.
- .NET Framework 4.8 (in Windows 10 und 11 enthalten).

## Berechtigungen

Keine besonderen Berechtigungen nötig. Der Mod liest und schreibt nur Dateien im Skriptordner.

## Technik

- Ziel-Framework: .NET Framework 4.8, Ausgabe als Klassenbibliothek (`VehicleInfoConsole.dll`).
- Script-API: ScriptHookVDotNet3 aus ScriptHookVDotNet Enhanced.
- Alle Pfade werden relativ zum Skriptordner (üblicherweise `scripts`) ermittelt; der Mod legt seinen Ordner `VehicleInfoConsole` dort an und funktioniert damit in jedem Skriptordner.
- Konfiguration: XML je Fahrzeug unter `VehicleInfoConsole/vehicles/`, Einstellungen in `VehicleInfoConsole/VehicleInfoConsole.ini`.
- Protokoll: `VehicleInfoConsole/VehicleInfoConsole.log`.
- Audiodateien: WAV-Dateien unter `VehicleInfoConsole/sounds/`; fehlt eine Datei, nutzt der Mod die in der DLL eingebettete Fassung.
- Standortsuche: eigene, statische Liste für Tankstellen, Autoservices, Werkstätten und Autowäschen. Die Daten wurden aus der WorldGuide-1.5.4-Datei `locations.dat` entpackt und enthalten alle Zapfsäulen sowie alle Servicebetriebe. Eine lesbare Fassung liegt als `info/Standorte.csv` bei. Die bearbeitbaren Laufzeitdaten stehen in `VehicleInfoConsole/locations.xml`. Neonfarbe und Neon-Bereiche werden beim Fahrzeug gespeichert und wiederhergestellt; auch die Airbag-Simulation ist enthalten.
- Oberfläche: eigene Zeichenroutine auf Basis von `GTA.UI`; die Hintergrundgrafik wird bevorzugt aus `VehicleInfoConsole/overlay/` im Skriptordner geladen. Alle dort liegenden PNG-Dateien erscheinen in den Systemeinstellungen unter „Overlay“ und lassen sich im Spiel umschalten. Fehlt die gewählte Datei, wird `vic_overlay.png` verwendet; fehlt auch diese, entpackt der Mod eine in der DLL eingebettete Kopie automatisch.
- Eigene Overlays: PNG mit Transparenz im Verhältnis 5:3, zum Beispiel 500 × 300 oder 1000 × 600 Pixel. Der Menühintergrund liegt in einer 1000 × 600 großen Grafik bei 960 × 560 Pixeln mit 20 px Rand rundum; außerhalb dieses Rechtecks darf das Overlay transparent sein, die Rect-Ecken bei (20, 20), (980, 20), (20, 580) und (980, 580) müssen vom deckenden Rahmen überdeckt werden.
- Fahrzeugdateien bleiben im XML-Format: Der vorhandene Serialisierer arbeitet ohne Zusatzbibliothek, die Dateien sind lesbar und ältere Konfigurationen werden beim Laden automatisch auf die stabile Profil-ID umgestellt. Doppelte Dateien werden zusammengeführt, temporäre und alte Sicherungsdateien regelmäßig entfernt. JSON würde hier keinen Vorteil bringen.

## Beispiel-Dateistruktur

```
<Skriptordner>/
├── VehicleInfoConsole.dll
└── VehicleInfoConsole/
    ├── VehicleInfoConsole.ini
    ├── VehicleInfoConsole.log
    ├── overlay/
    │   ├── vic_overlay.png
    │   └── <eigenes Overlay>.png
    ├── sounds/
    │   ├── car_lock.wav
    │   ├── car_unlock.wav
    │   ├── door_lock.wav
    │   ├── door_unlock.wav
    │   ├── car_hack.wav
    │   └── parking_beep_loop_lower.wav
    ├── locations.xml
    └── vehicles/
        └── <Profil-ID>.xml
```

## Hinweise

- Beim ersten Start werden Standardwerte in die INI geschrieben; fehlende Schlüssel ergänzt der Mod auch in einer vorhandenen Datei.
- Fahrzeugkonfigurationen werden über eine stabile Profil-ID zugeordnet. Beim Übernehmen eines vorhandenen Fahrzeugs werden Modell und Kennzeichen abgeglichen; der Laufzeit-Handle dient nur noch der Verwaltung im Speicher. Ausgeschlossene Kennzeichen stehen in der INI.
- Fehlende Ordner und Dateien legt der Mod beim Start selbst an. Eigene Audiodateien können die mitgelieferten WAV-Dateien im Ordner `sounds` ersetzen.
- Bei Auswahl eines Fahrzeugdienstes setzt der Mod eine farbige Route zum Ziel; die Farbe unterscheidet die vier Dienstarten. „Dienst zurücksetzen“ entfernt Route und Ziel.
- Nach einem Spiel-Update müssen ScriptHookV und ScriptHookVDotNet Enhanced zur neuen Spielversion passen.
