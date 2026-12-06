# Changelog – VehicleInfoConsole

**Stand:** 0.22.3 (05.12.2026)  
**Vergleichsbasis:** DriverInfoSystem 1.1.8  
**Charakter:** VehicleInfoConsole ist die portierte und deutlich erweiterte Weiterentwicklung von DriverInfoSystem. Es ist keine reine Versionsaktualisierung, sondern ein neuer Mod mit neuer Oberfläche, neuem Datenmodell, neuem Konfigurationsordner und anderer technischer Basis.

Die vollständige Versionshistorie mit allen Zwischenschritten steht in [Versionshistorie.md](Versionshistorie.md). Der aktuelle Funktionsumfang ist in [Beschreibung.md](Beschreibung.md) dokumentiert.

## Kurzüberblick

- Umstellung von ScriptHookVDotNet2 auf **ScriptHookVDotNet Enhanced / ScriptHookVDotNet3**.
- Unterstützung für **GTA V Legacy und GTA V Enhanced**.
- Neuer Name und neuer Datenordner: **VehicleInfoConsole** statt DriverInfoSystem.
- Neue deutsche Oberfläche
- Fahrzeugverwaltung mit stabiler Profil-ID statt Handle-basierter Dateinamen.
- Vorhandene Fahrzeuge werden beim Start, nach einem Skript-Reload und beim Laden eines Spielstands übernommen statt doppelt gespawnt.
- Neue Fahrzeugdienste mit 74 Standorten, Routen und Kartenblips. (Tankstellen, Reparatur-Service, Waschanlagen und Werkstätten)
- In-Game-Marker-Editor mit F9.
- Umfangreiche neue Fahrzeugfunktionen und Anzeigen.

## Schwerpunkte gegenüber DriverInfoSystem

VehicleInfoConsole ist keine reine Portierung von DriverInfoSystem 1.1.8. Gerade Parksensoren und Blinker zeigen den Unterschied: Aus einfachen Zusatzfunktionen wurden eigenständige Systeme mit eigener Erkennung, Bedienung und Konfiguration.

### Parksensoren: von der Abstandsmessung zum Assistenzsystem

**DriverInfoSystem 1.1.8 (Basis):** Zwei Messstrahlen am Fahrzeugheck mit festem Radius und festem Nahbereich; gemessen wurde ausschließlich die Kollisionsfläche. Piepton und Dauerton waren fest verdrahtet, eine Konfiguration gab es nicht.

**VehicleInfoConsole:**
- Drei Messstrahlen (links, rechts, Mitte) statt zwei; schmale Hindernisse und Motorräder werden auch mittig erfasst.
- Messradius von 25 cm auf 10 cm reduziert, damit der Strahlstart die letzten Zentimeter nicht mehr „auffrisst“.
- Zusätzliche, synchrone Abstandsmessung zu Fahrzeugen über deren Modellmaße (Bounding-Box). Der Dauerton kommt dadurch auch bei parkenden Autos vor der Berührung, obwohl deren Kollisionshülle deutlich hinter dem sichtbaren Stoßfänger liegt.
- 150-ms-Nachlauf gegen Flackern durch den asynchronen Raycast.
- Schnellere Piepfolge bis 150 ms; Dauerton ab 15 cm.
- Reichweite (`PARKING RANGE`, Standard 1,8 m) und Dauerton-Abstand (`PARKING CONTINUOUS DISTANCE`, Standard 0,15 m) in der INI einstellbar.
- Piept ohne gehaltene Rückwärts-/Bremstaste, solange der Rückwärtsgang eingelegt ist; jetzt stumm im Pause-Menü.
- Ton aus den mitgelieferten WAV-Dateien mit Rückfall auf die in der DLL eingebettete Fassung. (kann im Ordner einfach durch eigenen Ton ersetzt werden)

### Blinker: von der einfachen Blinkanzeige zum richtungsabhängigen Blinkersystem

**DriverInfoSystem 1.1.8 (Basis):** Simple Blinkerfunktion mit automatischer Rückstellung.

**VehicleInfoConsole:**
- Echte Fahrzeugblinker links/rechts über die Spiel-Natives, unabhängig vom Warnblinker.
- Controller: Steuerkreuz hoch/runter; Tastatur: Pfeil links/rechts.
- Erneutes Drücken derselben Seite schaltet aus, die andere Seite wechselt die Richtung.
- Automatische Rückstellung über den tatsächlichen Lenkwinkel in Grad: scharf ab 6° in Blinkerrichtung, aus unter 2°, mit 150 ms Mindestlaufzeit. Das funktioniert mit Controller, Tastatur und Lenkrad gleich.
- Vorzeichen-Kalibrierung über die Gierrate, damit die Rückstellung unabhängig von der Konvention der Engine auf der richtigen Seite auslöst.
- Im Sensoren-Menü ein- und ausschaltbar, je Fahrzeug gespeichert (`USE INDICATORS`, Standard AUS).
- Während offener GUI und solange das Fahrzeug nicht auf allen Rädern steht, deaktiviert.

## Korrekturen

- RB+A übernimmt auch offene, nicht alarmierte Fahrzeuge und schließt sie ab.
- Der Weggeh-Alarm schaltet nach einer Fernbedienungsaktion wieder scharf.
- Die Liste der gespeicherten Fahrzeuge bleibt beim Löschen aktuell; „Alle Fahrzeuge entfernen“ erfasst auch zwischenzeitlich erschienene Fahrzeuge.
- Die Wiederherstellung lädt Modelle über mehrere Frames und blockiert die Mod nicht mehr.
- Der Airbag wird bei jedem Einstieg neu vermessen.
- Einfahren in einen Dienst löscht weder die eigene Route noch den GPS-Wegpunkt; „Alle“-Blips bleiben bis zur manuellen Auswahl.
- Tempomat- und Abstandsanzeige hängen nicht mehr an der Tankanzeige, bleiben aber bei fehlender Minimap ausgeblendet.
- Dienstfarben sind zentral definiert; Marker, Ringe, Kegel und Dienstbalken nutzen dieselben Werte.
- Zeit-, Zonen- und INI-Verarbeitung sind gegen ungültige Werte und Encoding-Verluste abgesichert.

## Hinzugefügt

### Fahrzeugverwaltung und Persistenz

- **Stabile Profil-ID** pro Fahrzeugkonfiguration. Der Laufzeit-Handle ist nicht mehr Teil der gespeicherten Identität.
- XML-Dateien werden als `<Profil-ID>.xml` gespeichert.
- Automatische Umstellung älterer handlebasierter Dateinamen auf die Profil-ID.
- **Übernahme vorhandener Fahrzeuge** statt doppeltem Spawnen:
  - beim Spielstart,
  - nach einem Skript-Reload (Insert),
  - beim Laden eines Spielstands,
  - wenn das Fahrzeug bereits in der Welt steht.
- Abgleich über Modell und Kennzeichen, zusätzlich über die Profil-ID.
- Übernahme des aktuellen Spielerfahrzeugs hat Vorrang.
- **Auto-Entriegeln** für Fahrzeuge, die durch das Weggehen automatisch verriegelt wurden.
- **Regelmäßige Sicherung von Position und Zustand** während der Fahrt.
- **INI und Datenordner** liegen zuverlässig im `scripts`-Ordner; der AppData-Assembly-Cache wird ignoriert.
- **INI-Hinweis zu Wahrheitswerten** direkt in der Kopfzeile.
- Bereinigung doppelter Konfigurationen beim Laden.
- Automatisches Löschen nicht mehr benötigter `.tmp`-, `.bak`- und `.del`-Dateien.
- Atomares Schreiben der XML-Dateien über temporäre Dateien und Sicherungskopien.
- Quarantäne für defekte XML-Dateien (`.bad`).
- Konfigurationsordner relativ zur DLL; der Mod funktioniert damit in jedem Skriptordner.

### Oberfläche und Bedienung

- Neue deutsche Oberfläche mit eigenem UI-Kit.
- Hauptmenü mit:
  - Systemeinstellungen,
  - Fahrzeugfunktionen,
  - Fahrzeugdiensten,
  - Steuerung,
  - gespeicherten Fahrzeugen.
- Einheitliche Einstellungsmenüs mit AN/AUS- und Mehrfachauswahl.
- Farbschemata: Gelb als Standard, außerdem Rot, Lila, Grün, Grau, Braun, Schwarz, Blau und Benutzerdefiniert.
- Einstellbare Einheiten (metrisch/imperial), Zeitformat (12h/24h) und Zeitquelle (Spiel/System).
- Animierte Hintergründe, abschaltbar.
- Startbildschirm einmal pro echtem Kalendertag.
- Fußleiste mit nativen GTA-Eingabetokens, die automatisch zwischen Controller und Tastatur wechseln.
- Steuerungsmenü mit sechs gleichzeitig sichtbare Steuerungszeilen, zwei Spalten und Scrollfunktion.
- Fahrzeugliste mit ID, Fahrzeug, Kennzeichen, Kilometerstand, Tankfüllstand, Zone und Straße.
- Fahrzeugliste mit sieben klar getrennten Detailzeilen.
- „Fahrzeug löschen“ und „Alle Fahrzeuge entfernen“ mit Sicherheitsabfrage.
- Eigene Overlay-Grafik, bevorzugt aus `overlay/vic_overlay.png`, mit eingebetteter Ersatzkopie.
- **Overlay-Auswahl** in den Systemeinstellungen: Alle PNG-Dateien aus `VehicleInfoConsole/overlay/` sind auswählbar; die Auswahl wird sofort angewendet und als `OVERLAY` gespeichert.

### Fahrzeugfunktionen

- Alarmanlage mit Weggeh-Alarm, einstellbarem Abstand, Blinklichtern und optionalem Ton.
- Automatische Türverriegelung ab einstellbarer Geschwindigkeit.
- Schnellentriegelung per Handbremse + B bzw. Leertaste + X.
- Türmarkierungen an Fahrer- und Beifahrertür, nachts dimmbar.
- Komfortbeleuchtung nach dem Aussteigen und optional beim Aufschließen.
- Komfortsteuerung für Cabrios (außerhalb des Fahrzeugs): Dach öffnen/schließen per gehaltener Tastenkombination.
- Ambientebeleuchtung mit Farbe, Helligkeit, Einschaltzeit und Überblendung.
- Parksensoren mit drei Messstrahlen, Erkennung von Fahrzeugen über die Modellmaße, kurzem Piepton und Dauerton im Nahbereich (Details unter „Schwerpunkte gegenüber DriverInfoSystem“).
- Airbag-Simulation.
- Tür-offen-Warnung mit Ford-Ton nach 10 Sekunden und danach alle 4 Sekunden.
- Blinker mit automatischer Rückstellung über den Lenkwinkel, Bedienung per Steuerkreuz oder Pfeiltasten.
- Abstandssensor/Bremsassistent mit HUD-Warnbalken.
- Tempomat über A/Enter ab 29 km/h, Abschaltung über Bremse oder Handbremse.
- Elektroautos ohne Kraftstoffverbrauch und mit Anzeige „Elektrisch“.
- Kraftstoffsystem mit Tankanzeige, Reichweitenverbrauch, niedrigem Füllstand und Blinkwarnung.
- Geteilte Statusanzeige für Tank, Fahrzeugzustand und Schmutzgrad.
- Anzeige von Schmutzgrad und Fahrzeugzustand in den Fahrzeuginformationen.
- Fahrtinformationen: Gesamtstrecke, Gesamtzeit, Fahrtstrecke, Fahrtzeit, Höchstgeschwindigkeit, Durchschnittsgeschwindigkeit, meistbesuchte Zone, aktuelle Zone, Haupt- und Querstraße.
- „Fahrt zurücksetzen“ mit Bestätigung.
- Speicherung und Wiederherstellung von:
  - Position und Ausrichtung,
  - Lackierung und eigenen Lackfarben,
  - Felgen, Aufsätzen und Varianten,
  - Extras und Umschaltmods,
  - Design (Livery),
  - Kennzeichen,
  - Radio,
  - Kraftstoffstand und Tankvolumen,
  - Elektrostatus,
  - Schmutzgrad,
  - Zustand von Karosserie, Motor und Tank,
  - Dachzustand, Verriegelung und Alarmanlage,
  - Ambientelicht, Komfortlicht, Parksensoren, Airbags, Türwarnung, Blinker, Abstandssensor und Tempomat.

### Fahrzeugdienste und Standorte

- 74 Fahrzeugziele:
  - Tankstellen,
  - Autoservices,
  - Werkstätten,
  - Autowäschen.
- Modus „Nächste“ mit farbiger Route und Wegpunkt.
- Modus „Alle“ mit Kartenblips für alle Standorte.
- Blips mit gemeinsamen Namen je Dienst und Durchblättern in der Kartenliste.
- „Dienst zurücksetzen“.
- Grüne, blaue, orange und pinkfarbene Marker (mit pulsierenden Ringen und Lichtsäule) und Routen. (Farben frei wählbar)
- Klassische Bodenkegel über `MODERN MARKERS` wählbar.
- Tanken mit füllender Tankanzeige.
- Autoservice mit Reparatur inklusive Fenster, Lichter und Stoßfänger.
- Autowäsche mit Wassernebel, sinkendem Schmutzgrad, Cooldown und Mindestschmutz.
- Werkstatt als Orientierung; Anpassung erfolgt wie im Spiel.

### Marker-Editor

- F9 öffnet und schließt den Marker-Editor.
- Feste Bedienleiste am linken Bildschirmrand.
- Nächstgelegener Standort ist beim Öffnen vorausgewählt.
- Standorte auswählen, Kategorien wechseln und Marker verschieben.
- Teleportieren zum ausgewählten Standort.
- Neue Hauptstandorte und neue Zapfsäulen anlegen.
- Zapfsäulen werden automatisch nummeriert und dem Hauptstandort zugeordnet.
- Nur selbst erstellte Marker sind löschbar.
- Speichern in `locations.xml`.
- Beim Verschieben: WASD/linker Stick, Shift für größere Schritte, A übernimmt, B verwirft.

### Konfiguration und Wartung

- INI mit fester Sektionsreihenfolge und kurzen Kommentaren.
- Fehlende Schlüssel werden beim Laden ergänzt.
- Wahrheitswerte akzeptieren `true`/`false`, `1`/`0`, `ja`/`nein`, `an`/`aus`, `on`/`off`.
- Kopfzeile mit Modname, Version, Erstellungsdatum und Datum der letzten Ergänzung.
- Getrennte Sektionen für System, Einstellungen, Türen, Alarm, Komfortlicht, Ambientelicht, Sensoren, Sicherheit, Kraftstoff, eigene UI-Farben und ausgeschlossene Kennzeichen.
- Drei getrennte Blinkzeiten für das Aufschließen (Blinkdauer 1, Blinkpause, Blinkdauer 2).
- Einstellbare Markerhöhe, Marker-Position und Dienstfarben.
- Automatische Protokollbegrenzung mit `.old`-Datei.
- Eigene Sounddateien im `sounds`-Ordner mit eingebettetem Fallback.
- Detaillierte Fehlerprotokolle statt Spielabsturz bei typischen Fehlern.

## Geändert

- **Name:** DriverInfoSystem → **VehicleInfoConsole**.
- **Datenordner:** `scripts\DriverInfoSystem` → `VehicleInfoConsole` neben der DLL.
- **Ziel-Framework:** .NET Framework 4.5.2 → **.NET Framework 4.8**.
- **Script-API:** ScriptHookVDotNet2 → **ScriptHookVDotNet3 / Enhanced**.
- **Fahrzeugverwaltung:** `HackedCar` → `ManagedVehicle`.
- **Bordcomputer:** `DISComputer` → `VehicleComputer`.
- **Konfiguration:** `VehicleConfig`/`GTAVehicleConfig` → `VehicleProfile`/`VehicleState`.
- **Türmarker:** `HCDoorMarker` → `DoorMarker`.
- **Menüs:** `PersistentVehiclesMenu` → `SavedVehiclesMenu`, `GMHLMenu` → `ComfortLightingMenu`, `AmbilightsMenu` → `AmbientLightsMenu`.
- **Standortsuche:** externe WorldGuide-DLL → `ServiceLocationGuide` mit statischer Liste.
- **Speicherung:** GTA-Decorators → XML-Dateien mit Profil-ID.
- **Fahrzeugdateien:** handlebasierte Dateinamen → stabile GUID-Dateinamen.
- **Fahrzeugliste:** Handle-Anzeige → Profil-ID und sieben Detailzeilen.
- **Tankanzeige:** Prozentwert wird aus aktuellem Füllstand und gespeichertem Tankvolumen berechnet.
- **Tankanzeige, Tempomat- und Abstandsanzeige:** werden bei ausgeblendeter Minimap gemeinsam versteckt.
- **GUI-Animation:** Öffnen/Schließen erst nach abgeschlossener Animation; kein Flackern bei schnellem Umschalten.
- **Auto-Ver-/Entriegeln:** beeinflusst den Motorzustand nicht; nur Schlüssel-Abschließen stellt den Motor ab, abhängig von der Komfortbeleuchtung.
- **INI-Reihenfolge:** `[SETTINGS]` zuerst, danach `[FUEL]` und die GUI-Sektionen alphabetisch; `[CUSTOM UI COLOURS]` und die ausgeschlossenen Fahrzeuge stehen ganz unten.
- **INI-Defaults:** metrisch, Blinklichter/Türwarnung/Blinker/Ambient aus, Tempomat an, Service-Farben an, Statusintervall 10 Sekunden.
- **Tankvolumen:** wird jetzt zusätzlich zum Füllstand gespeichert.
- **Schmutzgrad:** wird zusätzlich beim periodischen Sichern mitgeschrieben und gerundet gespeichert.
- **Fahrzeug-Spawn:** vorhandene Fahrzeuge werden übernommen; nur wenn keines vorhanden ist, wird neu erzeugt.
- **Spawn-Meldungen:** genaue Angabe von Fahrzeug, Kennzeichen und Grund statt allgemeiner Meldung.
- **Steuerungsmenü:** alle Tastenkombinationen für Tastatur und Controller, sowie der Möglichkeit die INI neu zu laden ohne einen Script-Reset durchführen zu müssen.
- **UI-Farbschema:** Gelb ist Standard; acht feste Akzentschemata plus Benutzerdefiniert.
- **Eingabehinweise:** native GTA-Tokens und automatische Controller-/Tastaturumschaltung.
- **Serviceziele:** vollständige statische Liste statt externer WorldGuide-Abfrage.
- **Serviceaktionen:** Tanken, Waschen und Reparieren laufen ohne Aussteigen mit Fortschrittsanzeige; der Hinweis nennt bei fehlendem Bedarf direkt den Grund, und Abschlüsse werden mit Modname und Version gemeldet. Alle drei Aktionen nutzen denselben Service-Cooldown.
- **Marker-Kegel:** `MARKER CONE POSZ` steht standardmäßig auf `-1.8`.
- **Fahrzeugzustand:** Lack, Mods, Extras, Radio, Kraftstoff, Schmutz und Einstellungen werden vollständig gesichert.
- **Fehlerbehandlung:** Absturzsicherung, ModLog, Quarantäne und atomare Dateioperationen.
- **Versionsschema:** neue Eigenständigkeit mit `0.x`-Versionen statt Fortführung der alten `1.x`-Reihe.

## Behoben

- **Doppelte Fahrzeuge nach Insert/Skript-Reload:** Das bereits vorhandene Fahrzeug wird jetzt übernommen, statt am alten Standort erneut zu spawnen.
- **Doppelte Fahrzeuge beim Laden eines Spielstands:** Das Fahrzeug aus dem Spielstand wird erkannt und übernommen.
- **Doppelte Fahrzeuge durch veraltete Positionen:** Der Abgleich erfolgt über Modell, Kennzeichen und Profil-ID, nicht nur über die gespeicherte Position.
- **Geister-XMLs:** Nicht übernommene neue Profile werden entfernt; nach dem Spawn bleibt die Datei beim laufenden Fahrzeug.
- **Doppelte Konfigurationsdateien:** gleiche Modell-/Kennzeichen-Kombinationen werden bereinigt.
- **Alte handlebasierte Dateinamen:** werden automatisch auf die Profil-ID umgestellt.
- **Falsche Spawn-Meldung:** „Spawn verschoben“ wurde durch genaue Gründe ersetzt, z. B. blockierter Standort, zu großer Abstand oder nicht ladbares Modell.
- **Position nach Reload/Absturz:** wird regelmäßig gesichert und beim Übernehmen aktualisiert.
- **Fahrzeug geht beim Wiedererscheinen verloren:** Modell wird vollständig geladen, bevor das Fahrzeug erzeugt wird.
- **Radio wird nicht wiederhergestellt:** Senderindex und Sendername werden gespeichert und wieder gesetzt.
- **Tankanzeige bei verstecktem Radar:** wird ausgeblendet; Tempomat- und Abstandsanzeige folgen jetzt demselben Zustand.
- **INI neu laden:** nutzt den richtigen Skriptordner; Änderungen an Service-Farben und Statusintervall werden übernommen.
- **GUI-Flackern:** schnelles Schließen und Wiederöffnen startet keine überlappenden Animationen mehr.
- **Auto-Ver-/Entriegeln:** startet oder stoppt den Motor nicht mehr.
- **Schlüssel-Abschließen:** stellt den Motor ab, außer die Komfortbeleuchtung ist noch aktiv und ihr Intervall läuft.
- **Fahrzeugzustand und Schmutz:** werden gespeichert, wiederhergestellt und in der Liste angezeigt.
- **Alte Profile ohne Tankvolumen:** zeigen `Tank: –` statt eines irreführenden Literwerts.
- **Sammeln-Schalter:** A und Links/Rechts setzen den Zustand nicht mehr im nächsten Frame zurück.
- **Menüauswahl:** stabile Fahrzeuglisten ohne Indexfehler.
- **Marker-Editor:** speichert zuverlässig und gibt die Spielfigur wieder frei.
- **Einstellungen:** werden vollständig gespeichert; fehlende INI-Schlüssel werden nachgetragen.
- **Kraftstoffberechnung bei langen Fahrten:** abgesichert; Fehler werden protokolliert statt das Spiel zu beenden.
- **Serviceaktionen:** prüfen Füllstand, Reparaturbedarf, Schmutz und Cooldown und zeigen passende Hinweise.
- **Ducken an Service-Markern:** `A`/Enter löst nur die Aktion aus; Ducken und Springen sind auch während der laufenden Aktion blockiert.
- **Service-Abschluss:** Die Benachrichtigung zeigt Modname und Version gelb, danach weiß „Tanken abgeschlossen“, „Wäsche abgeschlossen“ oder „Reparatur abgeschlossen“.
- **Marker-Kegel-Position:** Änderungen an `MARKER CONE POSZ` werden nach „INI neu laden“ direkt übernommen.
- **Fahrzeugdienste:** Wegpunkt und Blip werden beim Einfahren entfernt; „Alle“ setzt keinen Wegpunkt.
- **Türmarker und Türwarnung:** funktionieren auch nach dem Aussteigen und bei geöffneter Tür zuverlässig.
- **Blinker:** werden beim Auf- und Abschließen im Takt des Tons gesetzt.
- **Parksensoren:** kurzer Ton mit Mindestabstand, Dauerton im Nahbereich. Abstand optimiert. Im Pause-Menü verstummen die Töne.
- **Komfortlicht:** bleibt beim Verriegeln erhalten, solange die eingestellte Zeit läuft.
- **Cabrio-Dach:** Komfortsteuerung öffnet und schließt wieder als Umschalter.
- **Stabilität:** zahlreiche Null-, Index- und Ressourcenfehler abgefangen.

## Entfernt

- **Externes MenuV** als UI-Abhängigkeit; die Oberfläche wird jetzt vollständig selbst gezeichnet.
- **TouchKeyboardInterface**.
- **GTAVDebugClasses**, Debug-Fenster, `cDebugLog` und die alte Debug-Konfigurationsliste.
- **DecoratorExtensions** und GTA-Decorators zur Fahrzeugzustandsspeicherung; dafür XML-Profile.
- **Externe VehicleExtensions-DLL**; die benötigten Erweiterungen sind jetzt im Projekt.
- **Externe WorldGuide-DLL**; die Standortliste ist integriert.
- **ScriptHookVDotNet2**; der Mod setzt auf ScriptHookVDotNet3/Enhanced.
- **Handlebasierte Fahrzeug-Identität** in XML-Dateinamen und Oberfläche.
- **`DeleteOnExit` / MiniGamesExtended-Sonderlogik**, bei der Handbremse + Aussteigen das Fahrzeug gelöscht hat.
- **Alte DIS-Namen** wie `HackedCar`, `DISComputer`, `GTAVehicleConfig`, `HCDoorMarker`, `GMHLMenu`, `AmbilightsMenu` und `PersistentVehiclesMenu`.
- **Alte Debug- und PostBuild-Pfade** aus der Visual-Studio-Zeit.
- **Alte Decorator- und Debug-Abhängigkeiten** und nicht mehr benötigte Hilfsklassen.
- **Alte handlebasierte Lösch- und Suchlogik** für Fahrzeugdateien.

## Kompatibilität und Hinweise

- **DriverInfoSystem-1.1.8-Konfigurationen werden nicht automatisch übernommen.** Der Mod arbeitet mit dem neuen Ordner `VehicleInfoConsole` und dem neuen XML-Datenmodell. Auch die alte `DriverInfoSystem.ini` wird nicht gelesen; die Einstellungen werden im neuen Ordner neu angelegt.
- **VehicleInfoConsole-Profile vor 0.18.0** werden auf die stabile Profil-ID umgestellt. Fehlt in einem solchen alten Profil das Tankvolumen, zeigt die Liste `Tank: –`. Das Profil kann im Menü gelöscht oder durch erneutes Speichern des Fahrzeugs aktualisiert werden.
- **Bereits physisch vorhandene doppelte Fahrzeuge** in einem Spielstand werden nicht automatisch gelöscht. Die XML-Duplikate werden bereinigt, und neue Duplikate sollen nicht mehr entstehen. Eine alte Kopie im Spielstand muss gegebenenfalls einmalig manuell entfernt werden.
- **Voraussetzungen:** GTA V Legacy oder Enhanced, ScriptHookV, ScriptHookVDotNet Enhanced mit `ScriptHookVDotNet3.dll`, .NET Framework 4.8.
- **Datenordner:** `VehicleInfoConsole` im `scripts`-Ordner mit `VehicleInfoConsole.ini`, `VehicleInfoConsole.log`, `vehicles`, `sounds` und `overlay`.
- **Ausgabe:** Die fertige DLL und die Begleitdateien liegen unter `outputs/`.

## Weitere Dokumentation

- [Beschreibung.md](Beschreibung.md) – aktueller Funktionsumfang und Konfiguration
- [Tastenbelegung-und-Funktionen.md](Tastenbelegung-und-Funktionen.md) – alle Tasten und Menüs
- [Versionshistorie.md](Versionshistorie.md) – vollständiger Versionsverlauf seit 0.0.1
- [Standorte.csv](Standorte.csv) – lesbare Standortliste
