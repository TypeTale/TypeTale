# TypeTale · Versionshinweise

[简体中文](../../README.md#更新日志) · [繁體中文](../zh-Hant/CHANGELOG.md) · [English](../en-US/CHANGELOG.md) · [日本語](../ja-JP/CHANGELOG.md) · [한국어](../ko-KR/CHANGELOG.md) · [Español](../es-ES/CHANGELOG.md)<br>
[Português](../pt-BR/CHANGELOG.md) · [Tiếng Việt](../vi-VN/CHANGELOG.md) · [Français](../fr-FR/CHANGELOG.md) · **Deutsch** · [Bahasa Indonesia](../id-ID/CHANGELOG.md) · [Русский](../ru-RU/CHANGELOG.md)

[Zurück zu TypeTale](./README.md) · [Vollständiges Archiv auf vereinfachtem Chinesisch](../../README.md#更新日志)

## v9.1.103

### 1. Modelle und Generierung

**1.1** HappyWan ist als Rabattversion, Standard und Prime verfügbar. Alle unterstützen 480p, 720p und 1080p für Clips von 2 bis 45 Sekunden.

| CNY pro Sekunde bei Veröffentlichung | 480p | 720p | 1080p |
| --- | ---: | ---: | ---: |
| HappyWan (Rabattversion) | 0.15 | 0.30 | 0.60 |
| HappyWan | 0.26 | 0.51 | 1.02 |
| HappyWan Prime | 0.43 | 0.86 | 1.71 |

**1.2** Die Bildoptionen Schnell und Hohe Qualität wählen ein verfügbares Modell und wechseln bei Fehlern automatisch. Neu sind MiniMax H3 und omni-image-2.6 (flare und sunburst).

**1.3** Für Sprachmodelle gibt es die Optionen Hohe Qualität und Sparmodus. Die kürzere Liste enthält MiniMax-M4 und step-5. Bisherige Auswahlen bleiben gültig.

**1.4** Beide Videomodi mit Referenzen unterstützen Prompts für Start- und Endbild. Klarere Modellfamilien in Jimeng CLI.

**1.5** Kompatiblere Videokodierung, Reparatur schwarzer Bilder bei Bedarf und genauere Extraktion des letzten Bildes.

**1.6** Nach einem von der Plattform gemeldeten Fehler bleibt die Generierung nicht mehr als aktiv markiert.

### 2. Von Text zu Video

**2.1** Neue Projekte verwenden einen Prompt pro Einstellung mit Bildstil und Vorgabe, Untertitel wegzulassen. Bestehende Projekte bleiben unverändert.

**2.2** Aufeinanderfolgende Einstellungen einer Szene nutzen ein Standbild der vorherigen Umgebung statt automatisch das Video anzuhängen.

**2.3** Bewerte Ergebnisse unter den Videoversionen. Auf großen Bildschirmen gibt es mehr Platz für Video, Ideen und laufende Extraktionen.

**2.4** Die Ideengenerierung läuft beim erneuten Öffnen weiter. Das Limit von zwei Stunden pro Stapel entfällt.

**2.5** Fehler bei der Zuordnung von Material zu gleichzeitigen Projekten, beim Laden von Modellen und Schätzungen wegen verzögerter Preise sowie bei Szenenzusammenführung und Lichtanalyse behoben.

### 3. TypeTale Agent und KI-Projekte

**3.1** Ziehe Medien in die Projekterstellung. Der Agent erkennt die Inhalte und legt ein Projekt an.

**3.2** MiniMax-M4 und step-5 werden unterstützt. Die Chatliste lädt schneller.

### 4. Eigene Ansichten und Werkstatt

**4.1** Setze die Arbeit in einem neuen Chat fort. Alte Chats bleiben schreibgeschützt verfügbar. Ein kürzerer Kontext senkt den Verbrauch.

**4.2** Aktiviere oder installiere benötigte Plugins mit einem Klick. Veröffentliche private Abhängigkeiten zusammen mit der Ansicht.

### 5. Arbeitsfläche, Jimeng CLI und Skills

**5.1** Lokale Bilderzeugung, Sitzungsverlängerung und Speichern auf der Arbeitsfläche korrigiert. Für die Aufgabenübergabe stehen 3 Minuten bereit.

**5.2** Jimeng CLI wartet ohne Zeitüberschreitung auf das Ergebnis oder den manuellen Abbruch.

**5.3** Springende Fortschrittsanzeige, Wiederverbindung mit laufenden Aufgaben und falsche Fehlermeldungen zur Projekterstellung korrigiert.

### 6. Videobearbeitung, Drehbuchumwandlung und Export

**6.1** Lege die maximale Länge einer Einstellung fest. Zuverlässigere Dauerermittlung und Extraktion von Bildern, Untertiteln und Ton.

**6.2** Drehbuchumwandlung mit Fortschritt und Zeitüberwachung. Trennzeichen verschlüsselter Vorlagen, Fehlerbehandlung beim Einlesen und Fortsetzung nach Neustart korrigiert.

**6.3** Eingebrannte MP4-Untertitel und Referenzbilder korrigiert. Ohne exportierbare Medien öffnet sich kein leerer Ordner.

## v9.1.88

### 1. Eigene Ansichten und Marktplatz

**1.1** Füge Ansichten zu Projekten, Seitenleiste, Einstellungen, Bibliothek und Projekterstellung hinzu.

**1.2** Erstelle und ändere Ansichten im KI-Chat der Werkstatt, auch nach der Installation.

**1.3** Veröffentliche, kaufe, installiere, aktualisiere und entferne Ansichten auf dem Marktplatz.

**1.4** Halte Schaltflächen zum Verschieben gedrückt. Das gilt für Seitenleiste, Ansichtswechsel, Bibliothek und Einstellungen. Standardtasten lassen sich ausblenden und wiederherstellen.

### 2. Arbeitsfläche

**2.1** Die lokale Arbeitsfläche öffnet und wechselt schneller und kann eigene Ansichten anzeigen.

### 3. Schnitt und Export

**3.1** Direkter MP4-Export mit wählbarer Auflösung, Bildrate, Originalton, Synchronstimmen, Musik und Untertiteln.

**3.2** Übergänge, Geschwindigkeit, Untertitel, Überblendungen und lokaler Import ergänzt.

**3.3** Wechsle zwischen Eleven Music v2 und MiniMax Music 2.6 mit laufender Kostenschätzung.

**3.4** Vorschauen und Miniaturen zeigen auch Hochformate vollständig.

**3.5** Abgeschnittene lange Videos, fortgesetzte Wiedergabe nach Seitenwechsel sowie Lautstärke und Stummschaltung korrigiert.

**3.6** Schnellere Hochskalierung beim Export und Korrektur ungewollter Mehrfachauswahl von Spalten.

### 4. Sprachen

**4.1** Traditionelles Chinesisch, Englisch, Japanisch, Koreanisch, Spanisch, Portugiesisch, Französisch, Deutsch, Vietnamesisch, Indonesisch und Russisch ergänzen das Angebot auf 12 Sprachen.

**4.2** Vorlagen in den Einstellungen exportieren und Sprachpakete importieren. Updates behalten die Pakete bei.

### 5. Modelle und Videowerkzeuge

**5.1** TypeTale unterstützt Seedance 2.5 Flash für Video und folgende Sprachmodelle.

- OmniO-6.2-astra / OmniO-6.2-sol
- qwen4-max / qwen3.8-flash / qwen3.8-omni-flash
- GLM 5.2 / 5.3 / 5.3 Flash

**5.2** Videokontinuität, automatische Untertitelerkennung und Entfernung sowie Hochskalierung in der Cloud ergänzt.

### 6. TypeTale Agent

**6.1** Für alle freigeschaltet. F1 ersetzt den Schalter in der Titelleiste und wechselt zwischen Arbeitsbereich und Agent.

**6.2** Helles und dunkles Design, @-Verweise, Übernahme ausgewählter Karten rechts, Registerkarten und Eingabevervollständigung.

**6.3** Hintergrundbetrieb, Kosten je Runde und Abschlussmeldung. Standardmäßig werden nur kostenpflichtige Aktionen bestätigt.

**6.4** Kopiere einen Skill mit einem Klick in ein externes KI-Werkzeug. Importiere Archive und Ordner durch Ziehen oder Einfügen.

### 7. Von Text zu Video

**7.1** Wähle Bild- und Videomodell und maximale Cliplänge. Bei kürzerem Limit wechsle zurück oder erstelle nur passende Clips.

**7.2** Alle Materialbilder herunterladen und automatisch speichern, Videoversionen pro Einstellung wechseln und die Prompt-Erzeugung unterbrechen und fortsetzen.

**7.3** Figurenvarianten können das Ausgangsbild nutzen. Einstellungen ohne Referenzen werden mit Hinweis übersprungen. Nach Bestätigung geht es weiter.

**7.4** Stumme Stimmproben, veralteter Fortschritt bei Rückkehr und Verbindungsabbrüche bei langen Umwandlungen behoben.

### 8. Mit Skills arbeiten

**8.1** Die Qualitätsprüfung entfällt. Es bleiben Drehbuch, Materialextraktion und Einstellungsplanung. Prompts lassen sich weiterhin verfeinern.

**8.2** Die offizielle Liste enthält nur ausgewählte Skills und Assistentenfunktionen.

### 9. Weitere Verbesserungen und Korrekturen

**9.1** Textverarbeitung und Tastenkürzel aus der Navigation entfernt.

**9.2** Prompt-Vorlagen nach offizieller Herkunft, Verschlüsselung und Modellkategorie filtern und eigene Kategorien anlegen.

**9.3** Bis zu 9 Bilder oder Videos anhängen und Medien aus Supportantworten anzeigen.

**9.4** Schnellerer Start. Filter bei eingeklappter Seitenleiste, doppelte Figuren, Szenen und Objekte sowie Kostenübersicht korrigiert.

**9.5** 80 voreingestellte Stimmen ergänzt.

**9.6** Dauer direkt unter der Generierungsschaltfläche ändern.

**9.7** Rechtsklick auf eine Einzelaktion öffnet die entsprechende Stapelverarbeitung.

## v9.1.69

### 1. Arbeitsfläche

**1.1** Die eingebettete Webansicht nutzt dasselbe Konto und dieselben Funktionen wie im Browser.

**1.2** Alle Einstellungen erscheinen beim Öffnen. Per Rechtsklick zur gewünschten Einstellung springen.

**1.3** Einstellungen auf der Arbeitsfläche erstellen. Figuren-, Szenen- und Objektbilder werden in beide Richtungen synchronisiert.

### 2. Videomodelle

**2.1** MiniMax H3 Express kostet 0,01 CNY pro Sekunde. Schnell und preiswert mit einfacher Bildqualität in 480p oder 608p, nur mit Text oder visuellen Referenzen, ohne Audioreferenz.

**2.2** MiniMax H3 Pro mit 480p, 768p, 1080p und 2K. 768p springt nicht mehr auf 480p zurück.

**2.3** Beim Aktionsangebot gelten mindestens 3 Sekunden ohne Start- und Endbilder oder Lippensynchronisation. Alte Optionen werden angepasst.

**2.4** Auflösung, Seitenverhältnis und Dauer werden für dasselbe Modell zwischen offenen Projekten synchronisiert.

### 3. Figuren, Schauplätze und Requisiten

**3.1** Mehrere Elemente löschen und Bilder in den Papierkorb verschieben.

**3.2** Per JSON zwischen Computern übertragen.

**3.3** Erneutes Öffnen sendet laufende Bildaufträge nicht noch einmal.

### 4. Von Text zu Video

**4.1** Stile nach Realfilm, 3D und 2D gruppiert. Alte Projekte behalten eingestellte Stile.

**4.2** Die Planung berücksichtigt das Seitenverhältnis. Fehlt die Dauer, wird sie aus Dialogen geschätzt, statt Einstellungen in Blöcken von 5 Sekunden zu bündeln.

**4.3** Wiederholungen, Verbindungsabbrüche und laufende Aufträge verursachen bei eingereichten oder fertigen Videos keine doppelte Generierung oder Abrechnung.

**4.4** Das vorherige Video als Referenz behält vorhandene Referenzbilder bei.

**4.5** Videos bleiben nach Abschluss und erneutem Öffnen sichtbar. Unterbrochene Arbeit lässt sich fortsetzen.

**4.6** Während eines laufenden Durchgangs sind die Tasten gesperrt. Wiederholte Hinweise entfallen.

**4.7** Bei fehlenden Referenzen, zu wenig Guthaben oder fehlendem Schlüssel hält der Ablauf mit Erklärung an.

### 5. Mit Skills arbeiten

**5.1** Erst Drehbuch, dann Materialextraktion und Einstellungsplanung, zuletzt Projekterstellung.

**5.2** Der verteilte Text ergibt wieder das Drehbuch. Der erste Skill bestimmt das Format.

**5.3** Abbrechen stoppt die Abrechnung sofort. Offene Arbeit kann fortgesetzt werden.

### 6. KI-Assistent

**6.1** Texte und Prompts vergleichen und Änderungen einzeln rückgängig machen.

**6.2** Mit dem Einreihen endet die Runde. Das fertige Ergebnis erscheint im Chat.

**6.3** Websuche verfügbar.

### 7. Inferenz, Generierung und Konten

**7.1** Die vorherige und nächste Einstellung enthalten wieder ihre Prompts.

**7.2** Abgeschnittene Prompts werden nicht gespeichert. Bereits empfangene Ergebnisse bleiben bei Verbindungsabbruch erhalten.

**7.3** Downloads ohne Videodaten gelten als fehlgeschlagen. Beschädigte Videos erneut herunterladen.

**7.4** Guthaben bei Nutzung eines TypeTale-Schlüssels sichtbar. Kurz aufeinanderfolgende Aufladungen erfordern keine erneute Anmeldung.

**7.5** Die Startseite zählt Einstellungen mit fertigen Videos zum Fortschritt.

[Vollständiges Archiv auf vereinfachtem Chinesisch](../../README.md#更新日志) · [Zurück zu TypeTale](./README.md)
