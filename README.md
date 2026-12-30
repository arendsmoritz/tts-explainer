# TTS-Explainer

Ein Jupyter-Notebook zum Anhören und Vergleichen verschiedener Text-to-Speech-Verfahren:

| Engine | Verfahren | Voraussetzung | Ausgabe |
| --- | --- | --- | --- |
| eSpeak NG | regelbasierte Synthese | lokal installiert | WAV |
| gTTS | Google-Translate-Sprachausgabe | Internet | MP3 |
| Edge TTS | neuronale Microsoft-Sprachausgabe | Internet | MP3 |

Die Online-Dienste benötigen keinen API-Schlüssel, können sich aber ändern oder nicht verfügbar sein. Der eingegebene Text wird an Google bzw. Microsoft gesendet; daher keine vertraulichen Texte verwenden.

## Einrichtung

1. [uv installieren](https://docs.astral.sh/uv/getting-started/installation/). Python 3.12 oder neuer wird benötigt; uv kann Python bei Bedarf installieren.
2. Für den lokalen Vergleich eSpeak NG installieren, sodass `espeak-ng` im `PATH` liegt, z. B. unter Debian/Ubuntu `sudo apt install espeak-ng` oder unter macOS `brew install espeak-ng`. Ohne eSpeak NG funktionieren die Online-Engines weiterhin.
3. Im Projektverzeichnis ausführen:

   ```sh
   uv sync --locked
   uv run jupyter lab
   ```

4. `tts-vergleich.ipynb` öffnen, den Python-3-Kernel auswählen und alle Zellen der Reihe nach ausführen.

## Vergleichen und erweitern

Text und Stimmen in der Eingabezelle ändern und die folgenden Zellen erneut ausführen. Für eine andere Sprache müssen die Einstellungen aller Engines angepasst werden. Das Notebook zeigt pro erfolgreicher Engine einen Audioplayer und die benötigte Zeit; die erzeugten Dateien liegen in `audio/`. Dieser Ordner wird nicht versioniert.

Die Zeiten enthalten auch das Schreiben der Dateien und bei Online-Diensten die Netzwerkzeit. Unterschiedliche Stimmen und Audioformate sowie veränderliche Online-Dienste schränken die Vergleichbarkeit ein. Für weitere Engines eine asynchrone Funktion mit einem Ausgabepfad ergänzen und in `engines` eintragen.