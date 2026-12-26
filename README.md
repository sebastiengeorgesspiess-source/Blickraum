# Blickraum · Windows x64

[Portable ZIP · .NET included · 90 MB](https://github.com/sebastiengeorgesspiess-source/Blickraum/releases/tag/v0.9.0) · [Small ZIP · requires .NET Desktop 10 x64](https://github.com/sebastiengeorgesspiess-source/Blickraum/raw/refs/heads/main/Blickraum-0.9.0-win-x64.zip) · [Feedback](https://github.com/sebastiengeorgesspiess-source/Blickraum/issues)

Small ZIP SHA-256 · `13DC067689745A4357134AAF7EF7F21B9DAAE2963779098BC9F1144F985CCC2A`

**Unsigned preview / Unsignierte Testversion** · Independent project tested with XREAL One Pro. No affiliation with XREAL. This repository hosts downloads and instructions.

## Deutsch

Blickraum bringt echte Windows-Fenster auf eine als erweiterten Bildschirm angeschlossene Brille. Beispiel: links E-Mails lesen, rechts ein Video ansehen. Du wählst die Programme selbst.

1. ZIP vollständig entpacken. Die kleine ZIP-Datei benötigt **.NET Desktop Runtime 10 x64**. Wenn du die portable Ausgabe mit **runtime**-Ordner verwendest, lass diesen neben der EXE. Es benötigt kein Setup und fordert keine Adminrechte an. Auf verwalteten Geräten zuerst die IT-Freigabe prüfen.
2. Brille per USB-C mit Bildausgabe verbinden. **Windows + P → Erweitern** wählen. Das Notebook bleibt die Hauptanzeige.
3. **Blickraum.exe → Spatial Apps** öffnen. Die Zielanzeige kontrollieren. Mit **Demo → Auf Brille zeigen** ohne eigene Daten testen. Die Demo vor der eigenen Auswahl beenden.
4. Profil **Arbeit**, **Medien** oder **Zwei Fenster** wählen. Unter **Apps wählen** ein bis drei Programme von links nach rechts festlegen. Weitere lokale Desktop-Programme über **EXE** auswählen. Bei zwei Fenstern die Breite einstellen und **Speichern und starten** wählen.
5. Später auf **▶** beim Profil klicken. Blickraum sucht offene Fenster und versucht, fehlende Apps zu starten. Manche Apps, Anmeldefenster und Programme mit Mindestgrößen benötigen manuelle Hilfe. Tabs, Dokumente und Sendungen werden nicht wieder geöffnet.
6. In der Brille oben ein Fenster groß öffnen oder **Teilen** wählen. **Übersicht** bringt die Fenster zurück. Vor dem Abziehen **Ausgabe stoppen**. Das X am echten Fenster schließt die jeweilige App.

**Lesen und Tracking.** In der Live-Lupe zuerst eine andere Quellanzeige wählen. Für Text mit flacher 1:1-Ansicht beginnen. F9 zentriert, F10 fixiert bei aktivem Blickraum-Fenster. Kopfbewegungen steuern die Vorschau, die interaktiven Fenster bleiben fest. Keine Handsteuerung und kein 6DoF. Zusätzliche virtuelle Displays benötigen einen separat installierten Parsec Virtual Display Adapter.

**Privatsphäre.** Fenster und Benachrichtigungen können private Inhalte zeigen. Einstellungen liegen unter %LOCALAPPDATA%\Blickraum. Die App-Zuordnung ist an das Windows-Benutzerkonto gebunden. Tracking nutzt die lokale Sensorverbindung der Brille. Geschützte Videos können schwarz bleiben. Bitte keine vertraulichen Screenshots posten.

## English

Blickraum arranges real Windows apps on glasses connected as an extended display. For example, keep email on the left and a video on the right. You choose the apps.

1. Extract the entire ZIP. The small ZIP requires **.NET Desktop Runtime 10 x64**. For the portable build keep the included **runtime** folder beside **Blickraum.exe**. Check your IT policy on managed devices.
2. Connect your glasses using USB-C with video output. Press **Windows + P → Extend**. Keep your laptop as the main display.
3. Open **Blickraum.exe → Spatial Apps** and check the target display. Use **Demo → Show on glasses** to try it with sample data. End the demo before adding your own apps.
4. Select **Work**, **Media** or **Dual**. Click **Choose apps** and pick one to three apps in left-to-right order. Use **EXE** for other local desktop programs. Select the split ratio for two apps and click **Save and start**.
5. Click **▶** beside a profile to reuse it. Blickraum finds existing windows and attempts to launch missing apps. Some programs need manual selection or login. Minimum window sizes can limit layouts. Browser tabs, documents and playback sessions are not restored.
6. Use the top bar to enlarge an app or select **Split**. **Overview** restores the original positions. Select **Stop output** before disconnecting. Closing a real window closes the app.

**Reading and tracking.** Choose a different source display for the magnifier. Try flat 1:1 mode for text. With Blickraum focused, press F9 to recenter and F10 to lock the view. Tracking moves previews. Interactive windows stay fixed. No hand tracking or 6DoF. Optional virtual displays require a separately installed Parsec Virtual Display Adapter.

**Privacy.** Windows and notifications may show private content. Settings stay under %LOCALAPPDATA%\Blickraum. App associations are protected for the current Windows account. Tracking uses the local sensor connection. Protected videos may appear black. Please leave private information out of reports.

**Feedback welcome** · Please include your glasses model, Windows version, display scaling, app names and steps to reproduce the issue. / Bitte Brillenmodell, Windows-Version, Skalierung, Apps und Schritte zum Nachstellen angeben.
