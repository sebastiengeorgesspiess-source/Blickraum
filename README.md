# Blickraum · Windows x64

**[Kostenlos im Microsoft Store installieren · Get it free from the Microsoft Store](https://apps.microsoft.com/detail/9P5LF8LTH8XP)**

Mit dem Store entfällt das Entpacken der ZIP-Datei. Die folgenden Schritte zum Entpacken gelten nur für die portable Version.

The Store installs Blickraum directly. The ZIP extraction steps below apply only to the portable version.

## Portable ZIP · 0.15.1

**[Portable ZIP herunterladen / Download portable ZIP](https://github.com/sebastiengeorgesspiess-source/Blickraum/releases/download/v0.15.1/Blickraum-0.15.1-Portable.zip)** · 90.5 MB · .NET included

[Release notes](https://github.com/sebastiengeorgesspiess-source/Blickraum/releases/tag/v0.15.1) · [Feedback](https://github.com/sebastiengeorgesspiess-source/Blickraum/issues) · [Previous releases](https://github.com/sebastiengeorgesspiess-source/Blickraum/releases)

SHA-256 `aac4844969c30fe808c81cf120318f680273a549596c3b735fdcb45f6c0e4b87`

**ZIP · Unsignierte Vorschau / Unsigned preview** · Independent project tested with XREAL One Pro. No affiliation with XREAL. This repository hosts Windows downloads and instructions.

## Deutsch

Lies deine E-Mails in der Mitte der Brille oder arbeite in bis zu drei echten Windows-Fenstern nebeneinander. Mit **Übersicht** gehen die Fenster an ihren ursprünglichen Platz zurück.

1. Entpacke das ganze ZIP. Lass **Blickraum.exe**, **Blickraum.Sensor.exe**, den Ordner **runtime** und die Lizenzdateien zusammen. Auf einem Firmengerät gelten die Vorgaben deiner IT.
2. Verbinde die Brille per USB-C mit Bildausgabe. Drücke **Win + P → Erweitern** und lass das Notebook als Hauptanzeige eingestellt. Beginne mit 16:9 und ausgeschaltetem 3D-Modus.
3. Starte **Blickraum.exe** und prüfe die Zielanzeige. Mit **Demo → Übersicht** kannst du die Bedienung ausprobieren. **Demo beenden** verwirft Änderungen im Beispieltext.
4. Wähle unter **Apps wählen** bis zu drei Programme aus. **Einmal starten** lässt gespeicherte Profile unverändert. Bereits offene Fenster kannst du direkt über **Hinzufügen** auswählen. **Arbeiten** bringt sie auf die Brille.
5. Wähle eine Kachel und klicke auf **Lesen** für ein großes, mittiges Originalfenster. Die Schriftgröße änderst du in der jeweiligen App. **Teilen** zeigt zwei Fenster, **Übersicht** die Vorschauen. Zum Beenden **Ausgabe stoppen** wählen. Das X am Originalfenster schließt die App.
6. **Mehr** öffnet Profile, Größenregler, Tracking, Send to Space und die übrigen Werkzeuge. Mit **Ansicht speichern** und **Laden** kannst du eine Ansicht wiederverwenden. Tabs und Dokumente werden nicht gespeichert. Manche Programme lassen sich nur einmal öffnen oder benötigen eine Mindestbreite.

### Lesbarkeit und Bedienung

- Vorschauen mit der Maus ziehen, per Mausrad vergrößern oder per Rechtsklick fixieren. Die **Gebogene Vorschau** lässt die mittlere Hälfte gerade. **Gerade** schaltet die Randkrümmung zum Vergleich aus. Bei UltraWide entfällt die zusätzliche Krümmung. Prüfe an der Brille, dass 3D / Full SBS aus ist.
- Die Kopfsteuerung bewegt Vorschauen. Die Originalfenster bleiben auf dem Windows-Bildschirm. F9 zentriert, F10 fixiert bei aktivem Blickraum-Fenster. Der Xbox-Controller ist optional. Zusätzliche virtuelle Monitore benötigen einen separat installierten Parsec Virtual Display Adapter. Kein 6DoF und keine Handsteuerung.
- **Mehr → Studio öffnen** führt zu Lesetext, Live-Lupe und 3D. Speichere deine Ansicht vor dem Wechsel.

**Datenschutz.** Fenster und Mitteilungen können private Informationen zeigen. Geschützte Videos können schwarz bleiben. Schwarzbild sperrt Windows nicht und stoppt keinen Ton. Profile liegen unter `%LOCALAPPDATA%\Blickraum`. Der Sensorhelfer fragt nur die lokale USB-Verbindung der Brille ab. Die lokale API ist anfangs ausgeschaltet und verwendet einen temporären Schlüssel auf diesem PC. Teile ihn nicht. Einzelheiten stehen in **Liesmich.txt**.

## English

Keep one app centered for reading or work in up to three Windows apps side by side. **Overview** restores the original positions.

1. Extract the entire ZIP. Keep **Blickraum.exe**, **Blickraum.Sensor.exe**, **runtime** and the license files together. Follow your IT policy on managed computers.
2. Connect the glasses over USB-C with video output. Select **Win + P → Extend** and keep the laptop as the main display. Start in 16:9 with 3D off.
3. Run **Blickraum.exe**, check the target display and try **Demo → Overview**. **End demo** discards edits in the sample windows.
4. Use **Choose apps** for up to three programs. **Start once** leaves saved profiles intact. You can also **Add** an open window. Click **Work** to arrange the windows on the glasses.
5. Select a tile and choose **Read** to center one original window. Use the app’s own zoom for larger text. **Split** shows two windows. **Overview** restores previews. Choose **Stop output** before disconnecting. Closing an original window closes the app.
6. **More** opens profiles, size controls, tracking and Send to Space. Use **Save view** and **Load** to reuse a layout. Tabs and documents are not saved. Some apps limit the number or minimum size of their windows.

### Reading and controls

- Drag previews to move, scroll to zoom or right-click to pin. **Curved preview** keeps the center half straight. Use **Straight** to compare. Hardware UltraWide disables the extra curve. Turn off 3D / Full SBS on the glasses.
- Tracking moves previews. Interactive windows remain on the Windows display. With Blickraum focused, F9 recenters and F10 locks tracking. Xbox input is optional. Additional virtual monitors require a separately installed Parsec Virtual Display Adapter. No hand tracking or 6DoF.
- Save your view before switching to **More → Open studio** for the reader, magnifier and 3D tools.

**Privacy.** Windows and notifications may reveal private content. Protected videos may appear black. Black screen does not lock the PC or mute audio. Profiles are stored in `%LOCALAPPDATA%\Blickraum`. The sensor helper only contacts the local USB endpoint on the glasses. The optional local API is off by default and uses a temporary key on this PC. Keep the key private. See **Readme.txt** for details.

**Feedback welcome** · Please include your glasses model, Windows version, display scaling, app names and steps to reproduce the issue. / Bitte Brillenmodell, Windows-Version, Skalierung, Apps und Schritte zum Nachstellen angeben.
