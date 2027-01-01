# Dart Coach Kiesel Connector

## Deutsch

Dart Coach Kiesel nutzt eine eigene automatische Treffererkennung und bleibt eine reine Trainingsplattform für Einzelspieler. Für Online-Partien nutzt du weiterhin Autodarts.

Unter **Was ist Dart Coach Kiesel?** findest du das Erklärvideo in deiner Anwendungssprache. Die Desktop-GUI, die Weboberflächen und Android spielen den Film in der Connector-Seite ab. Im Terminal öffnet **Erklärvideo ansehen** einen Player mit Untertiteln im selben Terminalfenster. Mit **Tab** wechselst du zwischen den Bedienelementen und mit **Enter** löst du die gewählte Aktion aus. Die [offizielle Kiesel-Infoseite](https://dc-hohenstein.de/dart-coach-kiesel) öffnet sich über ihren eigenen Link.

1. **Dart Coach Kiesel Connector** in der Navigation öffnen. In der lokalen Desktop-GUI ist der Eintrag sofort sichtbar. Sobald der Hub den Connector-Status liefert, erscheinen die Konten und Aktionen. Im Terminal Darts-Hub mit `--tui` starten und denselben Eintrag auswählen. Die lokale WebUI erreichst du am Webport des Hubs. Für Online-Webapp und Android-App zuerst die App bzw. den Browser mit dieser Hub-Installation verbinden.
2. **Gerätecode anfordern** am Vereinskonto oder Kiesel-Konto wählen. **Beide Konten koppeln** fordert beide Codes an. Öffne den jeweiligen Bestätigungslink, melde dich im Konto an, gib den Code vor dem angezeigten Ablauf ein und wähle dort das Board. Beide Konten und Autodarts können gleichzeitig angemeldet bleiben.
3. Der Connector zeigt pro Konto Board, Verbindungsstatus und den Stand einer neuen Freigabe. Mit **Kopplung abbrechen** beendest du die wartende Kopplung am Hub und behältst eine bestehende Kontoverbindung. Danach kannst du einen neuen Code anfordern. **Konto trennen** beendet gezielt die ausgewählte Kontoverbindung.
4. Das Dashboard zeigt automatisch die aktive Spielquelle, das Board und den Verbindungsstatus. Die zuerst vom Hub erkannte Partie belegt die Hub-Ausgaben bis zum bestätigten Spielende oder zur manuellen Freigabe. Bei einem kurzen Verbindungsabbruch bleibt die Belegung erhalten. **Board freigeben** gibt die Hub-Ausgaben frei. Die Partie läuft in Autodarts, im Vereinsportal oder in Kiesel weiter.
5. Für dasselbe physische KDD-Board wählst du in beiden Konten die passende Board-Zuordnung. Privatem Training kannst du beim Bestätigen ausdrücklich die Ausgabe an das Heimboard erlauben.

Nach der Bestätigung im Browser holt der Hub die Freigabe ab. Bei einer kurzen Server- oder Netzstörung versucht er es mit demselben Code bis zum angezeigten Ablauf erneut. Wenn der Code abgelaufen ist, fordere einen neuen an und bestätige das Board erneut.

Im Terminal öffnest du die Aktionen mit Enter. Der Code und der Link stehen auch als Text zur Verfügung. Die lokale Verwaltung ist für direkte Sitzungen am Hub oder im privaten Netz verfügbar. Für den Zugriff von außen verwende die Online-Kopplung. Online erfordert die Verwaltung eine gültige Hub-Kopplung. Die Browser und Apps erhalten den kurzlebigen Code, den Link und den Status. Geräte- und WebSocket-Token bleiben auf dem Hub.

## English

Dart Coach Kiesel uses its own automatic dart detection and will remain a single-player training platform. Continue to use Autodarts for online matches.

**What is Dart Coach Kiesel?** introduces Kiesel in a short video in your interface language. The desktop GUI, web interfaces and Android play the video on the connector page. In the terminal, **Watch introduction** opens a player with captions in the same terminal window. Use **Tab** to move between controls and **Enter** to activate the selected control. The [official Kiesel site](https://dc-hohenstein.de/dart-coach-kiesel) has its own link.

1. Open **Dart Coach Kiesel Connector** from navigation. The entry is visible as soon as the local desktop GUI opens. The accounts and actions appear when the Hub returns the connector status. In the terminal, start Darts-Hub with `--tui` and select the same entry. Open the local web UI on the Hub's web port. For the online web app and Android app, connect the browser or app to this Hub first.
2. Select **Request device code** for the club or Kiesel account. **Link both accounts** requests both codes. Open each confirmation link, sign in, enter the code before it expires and select the board in the account. Both accounts and Autodarts can stay signed in together.
3. Each account shows its board, connection state and the progress of a new pairing. **Cancel pairing** stops the pending attempt on the Hub and keeps an existing connection. You can then request a new code. **Disconnect account** ends the selected connection.
4. The dashboard automatically shows the active source, board and connection state. The first match the Hub detects owns its outputs until the match ends or you release the board. A brief connection interruption preserves that ownership. **Release board** frees the Hub outputs. The match continues in Autodarts, the club portal or Kiesel.
5. For the same physical KDD board, select its corresponding board in both accounts. When confirming a code for private practice, you can explicitly allow output on the home board.

After you confirm in the browser, the Hub fetches the approval. If there is a brief server or network outage, it retries with the same code until the displayed expiry. If the code expires, request a new one and confirm the board again.

Use Enter to select actions in the terminal. The code and link are also available as text. Local management is available for direct sessions on the Hub or from a private network. Use online pairing for access from outside your network. Online management requires a valid Hub pairing. Browsers and apps receive the short-lived code, link and status. Device and WebSocket tokens stay on the Hub.
