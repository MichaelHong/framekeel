[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · **Deutsch** · [Français](README.fr.md) · [العربية](README.ar.md) · [Português](README.pt.md)

# FrameKeel Studio

**Vom Drehbuch zum fertigen Film, Einstellung für Einstellung.** FrameKeel Studio ist eine lokale Arbeitsumgebung für unabhängige Filmschaffende, Animationsteams und Werbestudios. Wünscht der Kunde eine andere Aufnahme, vergleichen Sie die Varianten und ersetzen nur den betroffenen Abschnitt.

[FrameKeel Studio herunterladen (.zip)](https://github.com/MichaelHong/framekeel/releases/latest/download/FrameKeel-Studio.zip) · [Versionshinweise](https://github.com/MichaelHong/framekeel/releases/latest) · [SHA-256](https://github.com/MichaelHong/framekeel/releases/latest/download/SHA256SUMS.txt)

Kostenloser Community-Download. Getestet mit Chrome auf einem Mac mit Apple-Chip unter macOS. Oberfläche und Anleitungen in sieben Sprachen. Voreingestellt ist Englisch. Die Sprache lässt sich unter dem Logo oder in den Einstellungen der Arbeitsfläche ändern. Der Browser speichert die Auswahl. Zum Start sind weder Konto noch API-Schlüssel nötig. Cloud-Anbieter rechnen separat ab.

![Videomodelle, Richtpreise und eigene Bewertungen in FrameKeel Studio](screenshots/compare.png)

## Funktionen

- Gliedern Sie ein Drehbuch in bearbeitbare Handlungsschritte und Einstellungen. Verwalten Sie Startbild, Kamerafahrt und Anschluss getrennt und verwenden Sie Referenzen für Figuren, Orte und Requisiten mehrfach.
- Wählen Sie pro Einstellung zwischen einer Kamerafahrt über Bildebenen, dem Schnitt vorhandener Aufnahmen und der Videogenerierung. Mit Blender können Sie Kamerapositionen und Produktbeleuchtung vorab prüfen.
- Vergleichen Sie Bild-, Video-, Sprachsynthese-, Musik- und Textmodelle anhand von Richtpreisen und eigenen A/B-Proben.
- Trimmen Sie Clips, stimmen Sie Dialog und Untertitel ab und mischen Sie Musik. Prüfen Sie den lokalen Export anhand von Zeitmarken und trennen Sie die Kundenversion vom Projektarchiv.

## Download und Start unter macOS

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

- Öffnen Sie `Modelleinstellungen` → `Modelle vergleichen` → `Bilder`. Wählen Sie zwei Modelle und laden Sie zwei verschiedene lokale Bilder. Die Bewertung löst keine Generierung aus.
- Mit `Neues Filmprojekt` beginnen Sie ein Filmprojekt, mit `Videowerbung` einen Werbespot. Gespeicherte Projekte finden Sie unter `Alle Projekte`.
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

FrameKeel Studio · Community v62 · [GitHub](https://github.com/MichaelHong/framekeel) · `THIRD_PARTY.txt`
