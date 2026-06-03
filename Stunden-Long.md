#### Datum: ?

Kategorie nach Kalkulation: **Dokumentation**\
Gebrauchte Zeit: **10h**\
Was gemacht:
- Ausarbeitung des vollumfänglichen Dokumentationskonzepts, der Zielgruppen und Inhaltsformate für das Pflichtenheft
- Definition des iterativen Vorgehensmodells, der Arbeitspakete sowie des Meilenstein- und Zeitplans
- Spezifikation der Entwicklungsumgebung, der Build-Tools und der einzuhaltenden Code-Konventionen
- Erstellung des zentralen Projektglossars zur Sicherstellung einer einheitlichen Terminologie
- Rückmeldungen schreiben

---
#### Datum: 25.03.2026

Kategorie nach Kalkulation: **Dokumentation**\
Gebrauchte Zeit: **2.5h**\
Was gemacht:
- Recherche und Auswertung verschiedener Frameworks zur Test-Automatisierung JUnit 5, TestNG und Mockito für die Projektarchitektur
- Gegenüberstellung und systematische Bewertung von KI-Tools ChatGPT, GitHub Copilot und Tabnine hinsichtlich ihres architektonischen Nutzens

---
#### Datum: 26.03.2026

Kategorie nach Kalkulation: **Dokumentation**\
Gebrauchte Zeit: **2h**\
Was gemacht:
- Analyse und detaillierte Bewertung von Obfuscator-Tools ProGuard, yGuard und DashO
- Formatierung der Vergleichstabellen und Formulierung der professionellen Fazits zur Tool-Auswahl für die Projektdokumentation

---
#### Datum: 31.03.2026

Kategorie nach Kalkulation: **Dokumentation & Abnahme**\
Gebrauchte Zeit: **1.5h**\
Was gemacht:
- Gewichtung der Bewertungskriterien für Test-Automatisierung, KI-Tools und Obfuscator anhand der neuen Projektvorgaben
- Berechnung der finalen prozentualen Auswertungen für die Tool-Vergleiche
- Überarbeitung und Aktualisierung der Tabellen für die finale Projektdokumentation

---
#### Datum: 06.04.2026

Kategorie nach Kalkulation: **Dokumentation**\
Gebrauchte Zeit: **1h**\
Was gemacht:
- Kontrolle der Pull Requests
- Rückmeldungen schreiben

---
#### Datum: 13.04.2026

Kategorie nach Kalkulation: **Dokumentation**\
Gebrauchte Zeit: **1h**\
Was gemacht:
- Kontrolle der Pull Requests
- Rückmeldungen schreiben
- Einteilung der Issues

---
#### Datum: 20.04.2026
Kategorie nach Kalkulation: **Implementierung**\
Gebrauchte Zeit: **3h**\
Was gemacht:

- Infrastructure Package angelegt mit BrandingService und LocalizationService
- UI Controller implementiert: FourConnectGameController, HelpController, SettingsController 
- MainMenuController um Navigation zu Help und Settings erweitert 
- FXML-Dateien erstellt für alle neuen Screens 
- Sprachdateien angelegt 
- App lokal getestet, alle Screens funktionieren
- Merge-Konflikte auf GitHub aufgelöst
- Pull Request #200 erstellt

---

#### Datum: 21.04.2026
Kategorie nach Kalkulation: **Implementierung**\
Gebrauchte Zeit: **1.5h**\
Was gemacht:

- Tippfehler in BrandingService.java behoben 
- help.rules Text in messages_en.properties und messages_de.properties verbessert
- FXML-Dateien aus PR entfernt
- FourConnectGameController aus PR entfernt da dieser bereits in einem anderen Branch existiert

---

#### Datum: 22.04.2026
Kategorie nach Kalkulation: **Implementierung**\
Gebrauchte Zeit: **2h**\
Was gemacht:
- ModeMenuController hinzugefügt
- FourConnectGameController entfernt da in currentClassDiagram gehandelt
- Namen gefixt und .idea Ordner gelöscht

---

#### Datum: 23.04.2026
Kategorie nach Kalkulation: **Implementierung**\
Gebrauchte Zeit: **1.5h**\
Was gemacht:
- openHelp() in MainMenuController hinzugefügt
- FourConnectGameController hinzugefügt
- Fixes nach Review von tamaluc

---
#### Datum: 24.04.2026
Kategorie nach Kalkulation: **Implementierung**\
Gebrauchte Zeit: **1h**\
Was gemacht:
- Discord-Meeting
- letzten Fixes besprochen

---

#### Datum: 27.04.2026
Kategorie nach Kalkulation: **Implementierung**\
Gebrauchte Zeit: **5h**\
Was gemacht:
- initBoard() und updateBoard() in FourConnectGameController implementiert
- handleColumnInput mit Spalte-voll-Prüfung implementiert
- handlePlayMode implementiert
- App.java mit setRootAndGetController erweitert
- ModeMenuController angepasst um Spielmodus zu übergeben
- Merge-Konflikte in MainMenuController.java, FourConnectGame.fxml und MainMenu.fxml gelöst

---

#### Datum: 28.04.2026
Kategorie nach Kalkulation: **Implementierung**\
Gebrauchte Zeit: **2h**\
Was gemacht:
- Javadoc für alle Dateien hinzugefügt
- Copyright-Header für alle Dateien
- PR #198 und PR #208 reviewt
---
#### Datum: 30.04.2026
Kategorie nach Kalkulation: **Bugfixing & Implementierung **\
Gebrauchte Zeit: **2h**\
Was gemacht:
- Settings Fehlermeldung gefixt
- GameSessionService implementiert um Spielmodus und laufendes Spiel zu speichern
- Help-Navigation gefixt - zurück navigiert zum richtigen Screen
- Laufendes Spiel bleibt erhalten wenn man Help öffnet
- Statuslabel "Spiel läuft" entfernt
- Bugs in FourConnectGame.dropDisc() und restart() gemeldet
---

#### Datum: 02.05.2026
Kategorie nach Kalkulation: **Bugfixing & Implementierung **\
Gebrauchte Zeit: **5h**\
Was gemacht:
- GameSessionService vereinfacht - getPlayerOne(), getPlayerTwo(), setPlayers() entfernt
- Package UIGameController umbenannt zu UIFourConnectController
- GameSessionService komplett entfernt - ersetzt durch FourConnectGame.getInstance() und previousScreen als statische Variable in - FourConnectGameController
- HelpController zu Interface umgewandelt
- EndScreenController zu Interface umgewandelt
- FourConnectHelpController neu erstellt
- FourConnectEndScreenController neu erstellt
- ModeMenuController umbenannt zu FourConnectModeMenuController und ins UIFourConnectController Package verschoben
- Merge-Konflikte gelöst

---

#### Datum: 03.05.2026
Kategorie nach Kalkulation: **Bugfixing & Implementierung **\
Gebrauchte Zeit: **3h**\
Was gemacht:
- Lokalisierung implementiert - ResourceBundle in App.java eingebunden
- Alle FXML-Dateien auf %schlüssel umgestellt
- Properties-Dateien mit allen neuen Schlüsseln aktualisiert
- SettingsController angepasst - Sprache wird beim Wechsel neu geladen
- Admindoku erstellt

---

#### Datum: 04.05.2026
Kategorie nach Kalkulation: **Bugfixing & Implementierung **\
Gebrauchte Zeit: **2h**\
Was gemacht:
- "Dran: Spieler X" Label implementiert mit getCurrentPlayerIndex()
- Play Again Bug gefixt - endGame() vor handlePlayMode()
- Spielstand Bug gefixt - endGame() in handlePlayMode() vor neuem Spiel
- Fullscreen beim Start hinzugefügt

---

#### Datum: 05.05.2026
Kategorie nach Kalkulation: **Bugfixing & Implementierung **\
Gebrauchte Zeit: **2h**\
- MainHelpController erstellt für allgemeine Hilfe im Hauptmenü
- Admindoku aktualisiert mit Build-Script Informationen und final/ Ordner

---

#### Datum: 06.05.2026
Kategorie nach Kalkulation: **Bugfixing & Implementierung **\
Gebrauchte Zeit: **2h**\
- Letzte Reviews und Feinschliff

---

#### Datum: 18.05.2026
Kategorie nach Kalkulation: ** Testphase & Feinschliff**\
Gebrauchte Zeit: **1h**\
- Überblick über die neuen Issues
- Einschreibung in Issue: Test Coverage erhöhen

---

#### Datum: 30.05.2026
Kategorie nach Kalkulation: ** Testphase & Feinschliff**\
Gebrauchte Zeit: **3h**\
- JaCoCo Konfigurationsfehler analysiert und behoben - Counter von LINE auf INSTRUCTION geändert 
- beide Plugins auf Version 0.8.12 angeglichen 
- Minimum von 0.48 auf 0.55 angehoben
- Neue Tests für BrandingService geschrieben
- Neuen Test für LocalizationService geschrieben 
- Infrastructure Coverage von 56% auf 100% erhöht, Gesamtcoverage von 59% auf 63%
- PR #298 erstellt auf Branch test-coverage

---

#### Datum: 01.01.2026
Kategorie nach Kalkulation: ** Testphase & Feinschliff**\
Gebrauchte Zeit: **0.5h**\
- Reviews

---

#### Datum: 02.01.2026
Kategorie nach Kalkulation: ** Testphase & Feinschliff**\
Gebrauchte Zeit: **0.5h**\
- Reviews & Approves

---

#### Datum: 02.01.2026
Kategorie nach Kalkulation: ** Testphase & Feinschliff**\
Gebrauchte Zeit: **0.5h**\
- Reviews & Approves

---

#### Datum: 03.05.2026
Kategorie nach Kalkulation: ** Testphase & Feinschliff**\
Gebrauchte Zeit: **4h**\
- BrandingService und LocalizationService Tests aktualisiert
--FourConnectRulesTest erweitert: 5 neue Tests für getLastWinningPositions()
- FourConnectGameTest erweitert: Tests für getCurrentPlayerIndex(), dropDisc() mit Sieg, getWinningPositions()
- Gesamtcoverage von 59% auf 61% erhöht, FourConnect von 79% auf 82%, Infrastructure auf 100%
- PR test-coverage reopened und gepusht
- Reviewdog Warnungen gefixt
- Anwenderschulung und Projektbericht reviewed

---