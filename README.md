# Unity Input Patcher

Python tool that changes the legacy Unity `InputManager` settings in `globalgamemanagers`.
Use it to turn on options that the game does not show in its menu, for example **Invert Y Axis**.

A prebuilt Windows version is available on the [Releases](https://github.com/Daedolon/unity-input-patcher/releases) page.

## Compatibility

- Works with the Unity **Legacy Input Manager** only.
- Does not work with the Unity **Input System** package (new Input System).

## Usage

Close the game before you patch it.

### Windows (recommended)

1. Download the latest Win64 zip from [Releases](https://github.com/Daedolon/unity-input-patcher/releases) and extract it.
2. Keep the `.exe` file and the `_internal` folder in the same folder.
3. Run the tool. Example: apply the included "Invert Y axis" patch to E.E.R.I.E:

```
unity-input-patcher.exe "C:\Program Files (x86)\Steam\steamapps\common\EERIE" --patch "patches\eerie\invert-y.json"
```

If the game folder contains a `patch.json`, run the tool from that folder without arguments:

```
unity-input-patcher.exe
```

### Python

Installation:

```
git clone https://github.com/Daedolon/unity-input-patcher.git
cd unity-input-patcher
py -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
```

Run:

```
python unity_input_patcher.py "C:\Program Files (x86)\Steam\steamapps\common\EERIE" --patch "patches\eerie\invert-y.json"
```

If the working folder contains a `patch.json`, run without arguments:

```
python unity_input_patcher.py
```

### Undo a patch

Run the same command again. The tool changes the value back.

To restore the original files, use the game store's file verification (for example, Steam "Verify integrity of game files").

## Create a patch

1. Open `<Game>_Data\globalgamemanagers` in [UABE](https://github.com/SeriousCache/UABE) or [UABEA](https://github.com/nesrak1/UABEA).
2. Find the `InputManager` asset and select View Data.
3. Find the axis and field to change.
   Example: `[3] -> InputAxis data -> "Mouse Y" -> bool invert`.
4. Create a JSON file with this format:

```
{
  "id": "game-invert-y",
  "name": "Game - Invert Y Axis",
  "root_contains": ["Game_Data"],
  "file": "Game_Data/globalgamemanagers",
  "toggle": [
    {
      "type": "legacy_axis_field",
      "axis": 3,
      "axis_name": "Mouse Y",
      "field": "invert",
      "original": false,
      "patched": true
    }
  ]
}
```

| Key | Meaning |
|-----|---------|
| `id`, `name` | Names shown in the tool output. |
| `root_contains` | Files or folders that must exist in the game folder. The tool also checks the parent folder. |
| `file` | Path of the file to change, relative to the game folder. |
| `axis` | Index of the axis in the `InputManager` list. |
| `axis_name` | Optional. The tool stops if the axis at that index has a different name. |
| `field` | Name of the axis field to change. |
| `original`, `patched` | Value before and after the patch. |