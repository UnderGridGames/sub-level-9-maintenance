# SUB-LEVEL 9: MAINTENANCE

A first-person horror game. November 14, 1984: one night of temp work under the city.
Shut three valves. Keep the noise down.

Python and [Ursina](https://www.ursinaengine.org/). The models, textures, sounds and maps are
generated in code; dispatch's voice lines are stored inside `sub_level_9.py`.

## Run it

Python 3.13:

```
pip install -r requirements.txt
python sub_level_9.py
```

## What is here

| Path | What it is |
|---|---|
| `sub_level_9.py` | The whole game. Settings such as creature speed, fog and lamp time are in `CFG`, near the top. |
| `speech/` | Speech recognition model. Lets dispatch understand the player, offline. Without it the game still runs. |
| `itch/` | Page text, cover, background tile and screenshots for itch.io. |
| `build/` | Icon and version information for the Windows exe. |
| `licenses/` | Licences of the speech engine and model. |

## Windows build

On Windows, with the requirements installed:

```
pip install pyinstaller
pyinstaller --noconfirm --onedir --windowed --name SubLevel9 --icon build/icon.ico --version-file build/version.txt --workpath build/work --add-data "build/icon.ico;." --add-data "speech;speech" --collect-all ursina --collect-all panda3d --collect-all sherpa_onnx sub_level_9.py
```

The game ends up in `dist/SubLevel9`. Before sharing it, delete any file with `fmod` in its name
from that folder (the game does not use it) and include the licences of the bundled libraries.
Finished zips are over GitHub's 100 MB file limit, so they are not kept in the repository.

## Microphone

Off unless the player says yes. Speech is worked out on the player's own computer. The last few
answers are kept in memory while the game runs; nothing is saved to disk or sent anywhere.
