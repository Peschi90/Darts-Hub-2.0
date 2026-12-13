# Ereignisse und Textvariablen

## Vollständige Ereignistabelle

WLED (einschließlich WLED 2D), PixelIt, AWTRIX NG, GIF und HUB75 bieten in GUI, TUI, Weboberfläche, Webapp und Android dieselben Auslöser. Die Bezeichner in Klammern sind die Konfigurationsnamen. Gerätevoraussetzungen und Lizenzfreigaben gelten weiterhin. Caller nutzt eigene Ansageoptionen.

| Ereignis | Bedeutung |
| --- | --- |
| Idle / Spielerfarbe (`Idle`) | Ruhezustand/Grundanzeige im Spielablauf. |
| Match gestartet (`MatchStarted`) | Neues Match startet. |
| Neues Leg / Set (`LegStarted`) | Wechsel zum nächsten Leg oder Set im Match. |
| Genauer Aufnahmescore (`Score`) | Abgeschlossene Aufnahme mit exakter Punktzahl. |
| Aufnahme im Scorebereich (`ScoreRange`) | Abgeschlossene Aufnahme innerhalb eines Punktebereichs. |
| Einzelwurf auf Feld (`DartField`) | Treffer auf gewähltem Feld und optionalem Ring. |
| Single / Double / Triple (`Multiplier`) | Treffer mit dem gewählten Multiplikator unabhängig vom Feld. |
| Drei-Dart-Kombination (`Combo`) | Drei-Dart-Kombination, Reihenfolge unerheblich, kein Bust. |
| Checkout-Kombi (`CheckoutCombo`) | Ein bis drei Darts, die einen erfolgreichen X01-Checkout ergeben. |
| Cricket/Tactics-Mark (`CricketMark`) | Gewertete Marks ohne Abschluss oder Punkte. |
| Cricket/Tactics-Feld abgeschlossen (`CricketClosed`) | Dritte Mark erreicht, ohne Punkte. |
| Cricket/Tactics-Punkte (`CricketScored`) | Punkte erzielt; bei Cut Throat für offene Gegner. |
| Cricket/Tactics: Aufnahme ohne gewertete Treffer (`CricketNoScore`) | Nach dem dritten Dart, wenn die gesamte Aufnahme 0 Marks hat. |
| Cricket/Tactics: nicht gewertet (`CricketNoMark`) | Kein Zielfeld oder bereits für alle geschlossen. |
| Erste Cricket/Tactics-Mark (`CricketOpened`) | Erste Mark auf einem zuvor unberührten Feld. |
| Cricket/Tactics-Feld für alle geschlossen (`CricketClosedAll`) | Letzter Spieler schließt das Feld. |
| Cricket/Tactics: verborgenes Feld entdeckt (`CricketRevealed`) | Zielfeld erstmals von Autodarts aufgedeckt. |
| Bust / Überworfen (`Bust`) | Aufnahme ist überworfen. |
| Leg gewonnen (`GameWon`) | Spiel/Leg gewonnen. |
| Match gewonnen (`MatchWon`) | Match gewonnen; Ergebnis kann noch geöffnet sein. |
| Match beendet und verlassen (`MatchExited`) | Match beendet und tatsächlich verlassen/entfernt, auch bei Abbruch. |
| Highfinish (`HighFinish`) | Gewinn mit Abschluss-Score ab konfigurierter Schwelle. |
| Spieler beigetreten (`PlayerJoined`) | Spieler tritt der Lobby bei. |
| Spieler verlassen (`PlayerLeft`) | Spieler verlässt die Lobby. |
| Darts werden gezogen (`Takeout`) | Beginn des Herausnehmens der Darts. |
| Kalibrierung gestartet (`Calibration`) | Board-Kalibrierungsereignis. |
| Board-Erkennung gestoppt (`BoardStopped`) | Board-Erkennung wurde gestoppt. |
| Ruhemodus (`Sleep`) | Nach Matchende. Für WLED und HUB75 gilt der konfigurierte Timer, für PixelIt, AWTRIX und GIF fünf Minuten. |
| Autodarts getrennt (`Disconnected`) | Autodarts-Verbindung getrennt. |
| Anwendungsstart (`AppStart`) | Modul-Anwendungsstartaktion. |
| Leg gestartet (`GameStarted`) | Beginn jedes Legs, einschließlich des ersten. |
| Nach jedem Wurf (`Throw`) | Neuer Wurf; auch für Live-Anzeigen. |
| Spielerwechsel (`PlayerChanged`) | Aktiver Spieler wechselt. |
| Wurf oder Turnwechsel (`ThrowOrTurnChanged`) | Eine Regel reagiert auf neuen Wurf und neue Aufnahme, auch beim selben Spieler. |
| Neue Aufnahme (`TurnChanged`) | Beginn einer Aufnahme, auch beim selben Spieler. |
| Live-Spielstand (`LiveScoreboard`) | Start und Änderungen am Spielstand. HUB75 benötigt ein Layout. |
| White Horse (`CricketWhiteHorse`) | Drei verschiedene gültige Triple-Felder in einer Aufnahme, auf denen der Spieler zuvor keine Marks hatte. |

## Spielerfilter / Player filters

Öffne im Modul **Ereignisse**, wähle eine Regel und trage im Spielernamenfeld etwa `player2` ein. Speichere die Regel. In der TUI führt `DartsHub --tui` über dieselbe Modulseite und **Ereignisse** zum Spielerfeld. **Entwurf speichern** übernimmt die Änderung.

- `player1` bis `player6` stehen für die ursprünglichen Plätze im Match. Nach dem Ausbullen und bei Leg- oder Setwechseln bleibt die Zuordnung an die Spieler-ID gebunden. Ein neues Match erhält eine neue Zuordnung.
- Ein leerer Filter gilt für alle. Andere Namen werden ohne Beachtung der Groß- und Kleinschreibung verglichen. Ist die Position unbekannt, löst ein Platzhalter nicht aus.
- Bei WLED und HUB75 muss eine zusätzlich gesetzte Spielerposition ebenfalls passen. Position 0 lässt den Namen oder Platzhalter allein entscheiden.
- Beispiel für zwei gleichnamige Spieler. Wähle **Spielerwechsel**, trage `player2` ein und wähle deinen Effekt. Er startet, wenn der zweite Spieler an die Reihe kommt.

In GUI, web, the paired web app, Android or `DartsHub --tui`, open the module’s events, choose a rule, enter `player2` in the player name field and save the draft. WLED and its 2D mode, PixelIt, AWTRIX, GIF and HUB75 share the same triggers. The reserved values `player1` through `player6` follow the original player IDs across bull-off, legs and sets. A new match resets the mapping. A missing slot never matches a placeholder. Leave blank for everyone or enter a case-insensitive name. Any additional WLED or HUB75 position must also match. HUB75 live scoreboard requires a layout. Sleep uses the WLED or HUB75 timer, or five minutes after the match for the other modules.

## Regeln in der Android-App

Jede Regel lässt sich durch Tippen auf ihre Kopfzeile einzeln öffnen und schließen. Name, Auslöser und Aktivstatus bleiben sichtbar; getrennte Karten erleichtern die Übersicht. Neue Regeln öffnen sich direkt. Beim Zuklappen gehen Entwürfe nicht verloren. Zum Sortieren den Griff halten oder die Pfeile verwenden; der offene Zustand bleibt bei der Regel.

GUI: Ereigniskarte öffnen und speichern. TUI: `DartsHub --tui`, Modul auswählen, **Ereignisse**, Regel und Auslöser bearbeiten, dann **Entwurf speichern**. Der exakte Score benötigt eine Punktzahl, der Scorebereich zwei Grenzen.

## Bedingungen und Zeitpunkt

- Score/Scorebereich betreffen eine Aufnahme. Beim exakten Score wird nur die **Punktzahl** eingegeben, beim Bereich Minimum und Maximum. Einzelwurf-Effekte werden über **DMU** mit Feld und Ring oder Multiplikator konfiguriert.
- Einzelwurf-Punkte (`DartScore`) stehen nicht mehr zur Neuauswahl. Auch für animierte Matrix-Scores **DMU** mit Feld/Ring oder Multiplikator verwenden. Bereits gespeicherte und aus V1 importierte Altregeln behalten ihre Werte und Lizenzanforderungen.
- Feld/Ring etwa Triple 20; Multiplikator Single/Double/Triple feldunabhängig. Kombinationen z. B. `t20,t20,t20` oder `s20,d20,t20`.
- Gewinn ist von Match-Verlassen getrennt; Netzwerkunterbrechung allein ist kein Exit.
- Globale Ereignisse ohne Spieler blenden das Spielerfeld aus.
- WLED hat eigene Auswahlprioritäten und Lizenzanforderungen.
- Namensvorrang und Sortierung: [gemeinsame Funktionen](GEMEINSAM.md).

Use **DMU** with a field/ring or multiplier for single-dart effects, including animated matrix scores. `DartScore` is no longer offered for new rules. Saved and v1-imported legacy rules retain their values and license requirements.

## Checkout-Kombi / Checkout combo

Lege in WLED, Hub75, PixelIt, AWTRIX-NG oder GIF eine Ereignisregel mit dem Auslöser **Checkout-Kombi** an. Für 100 Restpunkte kannst du etwa `t20,d20` eintragen. Ein einzelnes `d20` passt auf ein Checkout mit genau einem Dart. Die Reihenfolge spielt keine Rolle. `s0` steht für einen allgemeinen Fehlwurf und `m20` für einen Fehlwurf auf das 20er-Feld. Autodarts muss den erfolgreichen X01-Abschluss bestätigen. Eine passende Regel hat für ihr Ziel Vorrang vor Game Shot, Match Shot und High Finish. In WLED und Hub75 gilt die Expertenfreigabe für Kombis.

Im Caller unter **Checkout → Checkout-Kombi-Sounds** etwa `t20,d20=finish100 | d20=finish40` eintragen. Die Namen stammen aus dem ausgewählten Soundpack und werden ohne Dateiendung eingegeben. Fehlt der Sound, greift die übliche Gewinnansage. Die Einstellungen lassen sich auch über die jeweilige Modulseite in `DartsHub --tui` bearbeiten.

Add a **Checkout combo** event rule in WLED, HUB75, PixelIt, AWTRIX-NG or GIF. For 100 points remaining, enter `t20,d20`. A single `d20` matches a one-dart checkout. Order does not matter. `s0` represents a generic miss and `m20` a miss on field 20. Autodarts must confirm a successful X01 finish. Matching rules take priority over Game Shot, Match Shot and High Finish for their targets. WLED and HUB75 use the existing expert access for combos.

Under **Caller → Checkout → Checkout combo sounds**, enter a mapping such as `t20,d20=finish100 | d20=finish40`. Use keys from the selected soundpack without the file extension. A missing sound keeps the normal win announcement. You can also edit these settings on the respective module page in `DartsHub --tui`.

## Textvariablen für PixelIt und AwtrixNG

In Schritttexte einsetzen. Ereignisse ohne Spieler oder Dart können leere Werte liefern.

| Variable | Bedeutung |
| --- | --- |
| `{playername}` | Spielername des Ereignisses |
| `{player-number}` | Spielernummer |
| `{score}` | Ereignisscore |
| `{dart-score}` | Letzter Dartscore |
| `{dart-number}` | Dartnummer in der Aufnahme |
| `{darts-thrown}` | Geworfene Darts im aktuellen Leg |
| `{turn-score}` | Aktueller Aufnahme-Score |
| `{points-left}` | Restpunkte |
| `{game-mode}` | Spielmodus |
| `{game-mode-extra}` | Zusatzangabe zum Modus |

Feste Spielerpositionen **p1 bis p6** unterstützen jeweils `{pN-playername}`, `{pN-points-left}`, `{pN-darts-thrown}`, `{pN-dart-number}`, `{pN-dart-score}` und `{pN-turn-score}`. N durch die Nummer ersetzen, z. B. `{p2-points-left}`.

Beispiele: `{playername} {points-left} D{dart-number}` für aktiven Spieler; `{p1-playername} {p1-points-left}` für eine feste Spielermatrix.

[Zur Übersicht](README.md)

Der frühere gespeicherte Typ `ThrowOrPlayerChanged` wird beim Laden/Import auf `ThrowOrTurnChanged` umgestellt. Der separate Spielerwechsel vergleicht die Spieleridentität; der kombinierte Typ berücksichtigt zusätzlich die Aufnahme-ID und Leg-/Set-Wechsel.

## Cricket, Tactics und Hidden Cricket

Die vier Trefferergebnisse Mark, Abschluss, Punkte und nicht gewertet sind pro Dart gegenseitig ausschließend. Punkte haben Vorrang vor einem gleichzeitigen Abschluss. Erste Mark, Abschluss für alle und Entdecken sind zusätzliche Zustandsübergänge. Standard, Cut Throat und No Score werden aus dem Autodarts-Scoring-Modus erkannt; No Score erzeugt keine Punkteereignisse. Noch verborgene Hidden-Cricket/Tactics-Felder werden nicht vorab verwendet. Korrekturen werden neu ausgewertet, unveränderte Nachrichten nicht wiederholt.

Neue PixelIt-/Awtrix-Textvariablen: `{cricket-scoring-mode}`, `{cricket-field}`, `{cricket-marks}`, `{cricket-turn-marks}`. Bei einem Cricket/Tactics-Trefferereignis ist `{score}` dessen erspielte Punktzahl, `{dart-score}` sein physischer Wert. `{game-mode-extra}` enthält Cricket, Tactics oder Hidden Cricket.

GUI und TUI: jeweiliges Modul → Regeln → Regel hinzufügen/bearbeiten → Cricket/Tactics-Auslöser wählen → Effekte/Schritte/Medien einstellen → speichern. Es gibt bei diesen Ereignissen keinen zusätzlichen Scorefilter. [Caller-Soundkeys und genaue Auslöser](../CALLER_SOUND_KEYS.de.md).


## Gespeicherte Bedingungen / Stored conditions

WLED, HUB75, PixelIt, AWTRIX NG und GIF speichern nur die zum Auslöser passenden Bedingungen:
`Score` die Punktzahl (`Minimum`), `ScoreRange` beide Grenzen, `DartField` Feld und Ring,
`Multiplier` nur den Ring, `Combo` nur die Kombination. Andere Auslöser benötigen
keine dieser fünf Bedingungen. Leere optionale Spielerfilter werden weggelassen;
gesetzte wirksame Filter und gültige Nullwerte (z. B. MISS) bleiben erhalten.
Die bestehende WLED-Altregel `DartScore` behält ihre beiden Grenzen.

Beim ersten Start der aktualisierten Version wird `settings.json` automatisch und
atomar bereinigt. GUI, TUI, lokale Weboberfläche und Webapp verwenden denselben
Speicherweg; kein Zurücksetzen und keine Neueinrichtung erforderlich. Alte Backups
werden beim Wiederherstellen bereinigt; neue Backups und HubX-Ereignispakete sind
kompakt. Unbekannte Auslöser und unbekannte Felder werden nicht gelöscht.
Bereits heruntergeladene Dateien und bestehende HubX-Veröffentlichungen bleiben
unverändert. In der TUI wie gewohnt das Modul bearbeiten und speichern; es gibt
keinen gesonderten Bereinigungsbefehl. Die internen Bearbeitungsmodelle und API-DTOs
können weiterhin Startwerte enthalten, damit ein Triggerwechsel konfigurierbar bleibt.
Diese Startwerte werden nicht als ungenutzte Ereignisbedingungen persistiert.

WLED, Pixelit, AWTRIX NG and GIF persist only the conditions their trigger uses:
`Score`: minimum/exact score; `ScoreRange`: both bounds; `DartField`: field and multiplier;
`Multiplier`: multiplier; `Combo`: combo. Other triggers omit all five. Empty optional
player filters are omitted; active filters and meaningful zero values are retained.
Legacy WLED `DartScore` keeps both bounds. Existing settings are cleaned atomically
when the updated host starts. GUI, TUI, local web and webapp share the same storage;
no reset or separate maintenance command is necessary. Old backups are cleaned on
restore, and new backups/HubX exports omit unused conditions. Unknown triggers and
fields are preserved. Existing downloads and published HubX items are not rewritten.
Typed editor/API models retain their editing defaults; storage removes inactive ones.

## Null-Punkte und No Score / Zero points and No Score

**Deutsch:** In Cricket, Tactics und Hidden Cricket lösen 0 Punkte keine normalen Score-/Scorebereich-Effekte aus (einschließlich des alten WLED-Einzelwurf-Scorebereichs). Bestehende Regeln bleiben gespeichert und gelten in anderen Spielmodi weiterhin, insbesondere X01. Die Caller-Ansagen bleiben unverändert. Der eigene Trigger **Cricket/Tactics: Aufnahme ohne gewertete Treffer** (`CricketNoScore`) reagiert einmal nach dem dritten Dart bei insgesamt **0 Marks**. Gültige Treffer zum Öffnen/Schließen eines Feldes sind kein No Score, auch wenn sie 0 Punkte bringen. `CricketNoMark` bleibt der separate Einzel-Dart-Trigger. Positive Punkte, DMU-/Miss-/Kombinationsregeln und die vorhandenen Cricket-Feldereignisse behalten ihr Verhalten.

GUI/Web/Webapp: In WLED, Pixelit, AWTRIX-NG oder GIF eine Ereignisregel anlegen und den neuen Cricket/Tactics-Trigger wählen. TUI: Modul → Ereignisse → Regel → Trigger `CricketNoScore`; danach Effekt/Anzeige wählen und speichern. Die bestehenden Lizenzregeln gelten auch für diesen Cricket/Tactics-Trigger.

**English:** In Cricket, Tactics and Hidden Cricket, zero points never activate generic score/score-range effects (including the legacy WLED single-dart score range). Existing rules remain stored and continue working in other modes, particularly X01. Caller announcements remain unchanged. **Cricket/Tactics: visit without scoring marks** (`CricketNoScore`) fires once after the third dart when the entire visit has **0 marks**. Valid opening/closing hits do not count as No Score, even when they score zero points. `CricketNoMark` remains the separate per-dart trigger. Positive scores, DMU/miss/combination rules and existing Cricket field events retain their behavior.

GUI/web/webapp: Create a rule in WLED, Pixelit, AWTRIX-NG or GIF and select the new Cricket/Tactics trigger. TUI: module → events → rule → trigger `CricketNoScore`, then choose the effect/display and save. Existing license rules also apply to this Cricket/Tactics trigger.

## Cricket/Tactics: White Horse

**Deutsch:** Der Trigger **CricketWhiteHorse** gilt in WLED, Pixelit, AWTRIX-NG und GIF nach dem dritten Dart: drei verschiedene gültige Triple-Felder, die der Spieler vor dieser Aufnahme noch nicht markiert hatte. Beispiel T20/T19/T18, zuvor jeweils 0 Marks. Gilt ebenso für Tactics und aufgedeckte gültige Ziele in Hidden Cricket sowie Standard, Cut Throat und No Score. Bereits markierte Felder, wiederholte Felder, ungültige Ziele und Miss zählen nicht. Die gemeinsame Auswertung nutzt den vom Server gelieferten Cricket-Zustand. Bestehende WLED-Lizenzregeln bleiben erhalten.

GUI/Web/mobile: Ereignisregel → Trigger **Cricket/Tactics: White Horse** → Effekt/Anzeige wählen → speichern. TUI: Modul → Ereignisse → Regel → **CricketWhiteHorse** → Effekt/Anzeige → speichern. Zusätzliche Zahlenbedingungen sind nicht nötig. Im Caller heißt der optionale Soundfile-Key **cricket_white_horse**; beispielsweise **cricket_white_horse.mp3** im Soundpack. Er ersetzt bei aktivierten Score-Ansagen die Marks-Ansage; ohne Datei bleibt die bisherige Marks-Ansage. Siegeransagen haben weiterhin Vorrang.

**English:** **CricketWhiteHorse** is available in WLED, Pixelit, AWTRIX-NG and GIF after dart three: three different valid triples, previously unmarked by the player (for example untouched T20/T19/T18). Also supports Tactics, valid revealed Hidden Cricket targets, Standard, Cut Throat and No Score. Previously marked/repeated fields, invalid targets and misses do not qualify. Detection uses authoritative Cricket state; existing WLED licensing remains unchanged.

GUI/web/mobile: event rule → **Cricket/Tactics: White Horse** → effect/display → save. TUI: module → events → rule → **CricketWhiteHorse** → effect/display → save. No numeric conditions required. Optional Caller key: **cricket_white_horse**, e.g. **cricket_white_horse.mp3** inside the soundpack. Replaces the marks call when score announcements are enabled; missing files retain normal marks calls. Winning announcements keep priority.

Definition: [NDA Guidebook, White Horse](https://www.arachnid360.com/wp-content/uploads/2010/03/NDA-Guidebook.pdf).

## Schnell navigieren / Quick navigation

**DE:** In GUI und Weboberfläche erscheint nach dem Scrollen unten rechts ein schwebender Pfeil **Nach oben**. Neue Regeln in WLED, Pixelit, AWTRIX-NG und GIF werden direkt geöffnet und ins Bild gescrollt. In der Android-App gibt es ebenfalls den Pfeil und den Sprung zur neuen Regel. TUI: Eine neue Regel öffnet direkt ihren Editor; **Pos1/Home** springt an den Anfang der Liste.

**EN:** GUI and web pages show a floating **Back to top** arrow at the bottom right after scrolling. New WLED, Pixelit, AWTRIX-NG and GIF rules open and scroll into view immediately. Android also provides the arrow and automatic rule focus. TUI opens newly added rules directly; **Home** moves to the beginning of the list.
