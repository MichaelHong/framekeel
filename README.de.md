[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · **Deutsch** · [Français](README.fr.md) · [العربية](README.ar.md) · [Português](README.pt.md)

# FrameKeel Studio

**Eine unendliche Arbeitsfläche für Film, Werbung und 3D-Animation.** FrameKeel Studio vereint Drehbuch, Bildvorlagen, Einstellungen und Schnitt in einem lokalen Projekt. Verfolge eine Szene bis zum fertigen Film oder springe gezielt zu der Einstellung, die eine neue Aufnahme braucht.

[FrameKeel Studio herunterladen (.zip)](https://github.com/MichaelHong/framekeel/releases/latest/download/FrameKeel-Studio.zip) · [Versionshinweise](https://github.com/MichaelHong/framekeel/releases/latest) · [SHA-256](https://github.com/MichaelHong/framekeel/releases/latest/download/SHA256SUMS.txt)

![Last Signal · Links stehen Drehbuch und Figurenentwurf, in der Mitte die Einstellungsliste, rechts drei importierte Bildstudien.](screenshots/canvas.png)

*Last Signal · Links stehen Drehbuch und Figurenentwurf, in der Mitte die Einstellungsliste, rechts drei importierte Bildstudien.*

## Die unendliche Arbeitsfläche | Eine Szene im Überblick

Platziere Text-, Bild- und Videoknoten frei und verbinde sie mit ihren Vorlagen. Zoome heraus, um die Sequenz zu sehen, oder folge einer Linie zurück zu Pips Entwurf. Bei vielen Knoten hilft die Anordnung nach Produktionsschritten oder im Raster.

Nutze eine Arbeitsfläche pro Szene oder dupliziere sie für einen anderen Einstieg. Figuren, Schauplätze und Requisiten stehen in der Projektbibliothek bereit. Du kannst Karten verschieben, ohne den Film umzuschneiden: Die Reihenfolge legt die Zeitleiste fest.

### Film und Serie | Eine Wendung in drei Einstellungen

Aus dem Rauschen kommt eine Stimme: „Pip, komm nach Hause.“ Die Totale zeigt, wie weit weg er ist. Die Kamera fährt auf seine leuchtenden Augen zu. Ein blauer Impuls am Empfänger gibt die Antwort, ganz ohne weiteren Dialog.

- Gliedere das Drehbuch in bearbeitbare Handlungsschritte oder erstelle direkt eine Einstellungsliste. Plane Bildausschnitt, Kamerafahrt, Licht, Dialog, Ton und Dauer.
- Beschreibe das Startbild getrennt von der Bewegung. Kombiniere KI-Videos, eigenes Material und 2,5D-Kamerafahrten durch Bildebenen.
- Spiele Varianten ab und wähle eine Aufnahme. Tausche nur die zweite Einstellung in der Zeitleiste aus. Die alte Fassung bleibt zum Vergleich erhalten.

### Werbung | Vom Produktbild zum Spot

Lege im Anzeigenmotiv Komposition, Produktdetails und Licht mit getrennten Referenzen fest. Wechsle im selben Projekt zum Werbevideo und nutze die archivierten Bilder weiter.

![Sunbeam · Erst das Gehäuse, dann das Objektiv, zuletzt der Auslöser im Takt der Musik.](screenshots/ad.png)

*Sunbeam · Erst das Gehäuse, dann das Objektiv, zuletzt der Auslöser im Takt der Musik.*

„Das Orange bleibt, die Spiegelung soll weicher sein.“ Vergleiche zwei Varianten der zweiten Einstellung mit dem Produktfoto. Ersetze nur diese Aufnahme. Der Einstieg und das Klicken am Schluss bleiben erhalten. Für exakte Geometrie nutzt du das 3D-Modell im virtuellen Studio.

### 3D-Animation | Erst die Bewegung, dann das Licht

Prüfe in der Blender-Vorvisualisierung Positionen, Verdeckungen und Kamerafahrten. Das untexturierte Modell gibt den Bildaufbau vor, die fertige Illustration Farben und Materialien.

![Virtuelles Studio · Bild 1 aus Cycles mit 50 mm Brennweite und Kamera-Keyframes bei Bild 1 und 96.](screenshots/studio.png)

*Virtuelles Studio · Bild 1 aus Cycles mit 50 mm Brennweite und Kamera-Keyframes bei Bild 1 und 96.*

Importiere eine vorbereitete .blend-Datei. Animiere Kamerabahn, Produktdrehung oder Licht per Keyframes. Prüfe das Bild in Workbench, das Licht in Eevee und Reflexionen in Cycles. Sechs Testbilder mit finalen Einstellungen helfen, die Renderzeit abzuschätzen. Ordne den fertigen Clip der Einstellung zu. Modellierung und Rigging erfolgen im separat installierten Blender.

### Schnitt und Auslieferung | Vom Zeitcode zurück zur Aufnahme

Schneide Clips, synchronisiere Dialoge und Untertitel, mische Musik und exportiere lokal eine MP4-Datei mit FFmpeg. Springe aus der Qualitätsprüfung zur betroffenen Stelle. Speichere die Kundenfassung getrennt vom bearbeitbaren Projektarchiv.

Vergleiche Funktionen, Richtpreise und eigene Beispiele für Bild-, Video-, Sprach-, Musik- und Textmodelle. Die Bilder sind eigens erstellte Blender-Renderings. Die Beispielprojekte sind nicht enthalten und dienen nicht als Modellvergleich.

[Videomodelle, Richtpreise und eigene Bewertungen in FrameKeel Studio](screenshots/compare.png)

## Download und Start unter macOS

Kostenloser Community-Download. Getestet mit Chrome auf einem Mac mit Apple-Chip unter macOS. Oberfläche und Anleitungen in sieben Sprachen. Voreingestellt ist Englisch. Die Sprache lässt sich unter dem Logo oder in den Einstellungen der Arbeitsfläche ändern. Der Browser speichert die Auswahl. Zum Start sind weder Konto noch API-Schlüssel nötig. Cloud-Anbieter rechnen separat ab.

[Node.js 24 LTS](https://nodejs.org/en/download) · [FFmpeg](https://ffmpeg.org/download.html)

Installieren Sie Node.js 24 LTS. Laden Sie oben `FrameKeel-Studio.zip` herunter, nicht das GitHub-Archiv `Source code`. Entpacken Sie die Datei per Doppelklick. Geben Sie im Terminal `cd` und ein Leerzeichen ein. Ziehen Sie den Ordner mit `start.mjs` ins Terminal und drücken Sie die Eingabetaste. Führen Sie beide Befehle aus. `npm install` ist nicht erforderlich.

```sh
node --version
node start.mjs
```

[http://127.0.0.1:5489/](http://127.0.0.1:5489/) · Öffnen Sie diese Adresse in Chrome. Lassen Sie das Terminal geöffnet. `Schnellstart` auf der Startseite öffnet die lokalen Anleitungen. Beim nächsten Start genügt `node start.mjs` im selben Ordner.

Installieren Sie FFmpeg und ffprobe für die lokale Medienprüfung und den Export. Beide müssen über PATH erreichbar sein. Prüfen Sie die Befehle vor dem Start im selben Terminal. Blender und Edge TTS sind optional und separat erhältlich.

```sh
ffmpeg -version
ffprobe -version
```

## Ohne Guthaben ausprobieren

- Erstelle ein Filmprojekt, verbinde Drehbuch und Bild und ordne die Knoten nach Produktionsschritten. Passe die Ansicht an, speichere und öffne das Projekt erneut.
- Öffnen Sie `Modelleinstellungen` → `Modelle vergleichen` → `Bilder`. Wählen Sie zwei Modelle und laden Sie zwei verschiedene lokale Bilder. Die Bewertung löst keine Generierung aus.
- Öffnen Sie nach der Freigabe eines Videos `Produktion` → `Zeitleiste`. Fügen Sie es mit + ein und kürzen Sie es. Unter `Rendern und exportieren` → `Video lokal rendern` prüfen und bestätigen Sie den lokalen Export.

## Dateien und Anbieter

Optional: Öffnen Sie nach dem ersten Start `$HOME/.ai-video-board-community/providers.env` als reinen Text. Ergänzen Sie nur eigene Schlüssel, etwa `DEEPSEEK_API_KEY`. Beschränken Sie die Zugriffsrechte wie unten und starten Sie neu. Schlüssel gehören nicht in Prompts oder Modellnamen.

```sh
chmod 600 ~/.ai-video-board-community/providers.env
```

Das Projekt bleibt lokal gespeichert. Online-Funktionen übertragen die benötigten Inhalte an den gewählten Anbieter. Prüfen Sie die Kosten vor der Bestätigung. Musik erstellen Sie separat bei Suno, laden sie herunter und importieren sie. Konten und Guthaben sind nicht enthalten.

Speichern Sie, warten Sie auf laufende Aufträge und beenden Sie das Programm im Terminal mit `Ctrl+C`. Sichern Sie vor Updates den gesamten Ordner `$HOME/.ai-video-board-community/` privat. Er enthält Projekte und Schlüssel. Teilen Sie weder Ordner noch private Protokolle und geben Sie die Ports 5489 und 5490 nicht im Internet frei.

## Fehlerbehebung

- Falls `node --version` fehlschlägt, installieren Sie Node.js 24 und öffnen Sie das Terminal erneut. Fehlt `start.mjs`, prüfen Sie den entpackten Ordner.
- Wenn die Seite nicht lädt, prüfen Sie die Terminalausgabe, beenden Sie eine frühere Instanz und prüfen Sie die Ports 5489 und 5490. Verwenden Sie die lokale Adresse statt index.html.

FrameKeel Studio · Community v63 · [GitHub](https://github.com/MichaelHong/framekeel) · `THIRD_PARTY.txt`
