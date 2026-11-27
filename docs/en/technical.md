# 🧩 Technical details

🌐 **English** | [Français](../fr/technical.md) | [Português](../pt/technical.md)

## Architecture

The project uses:

- Python
- Flask
- PyAutoGUI
- Tkinter (server window)
- HTML
- CSS
- JavaScript
- SVG

The Flask server serves the web interface and receives the Stratagem requests.

## Key execution

Each Stratagem runs in a separate thread so the HTTP response is not blocked.

The sequence follows this pattern:

```text
Ctrl (hold) → key1 → key2 → ... → Ctrl (release)
```

The hold key (Ctrl by default) can be changed in the server window with the **Capture** button.

There is a `0.1s` delay between keys to make sure the game registers the inputs correctly.

PyAutoGUI settings used:

```python
pyautogui.FAILSAFE = False
pyautogui.PAUSE = 0
```

## Loadout persistence

Slots are saved in the browser's `localStorage`.

No database is needed to store the loadout.

## Drag & Drop

| Platform | Behavior |
|---|---|
| Mobile | Long press of about 350 ms to start dragging |
| Desktop | Mousedown to start dragging |

## Translations

Interface strings live in `lang/<code>.json` (`pt`, `en`, `es`, `fr`):

- `gui`: texts of the server window (Tkinter)
- `web`: texts of the web page, served by `GET /lang`

The language is detected from Windows at startup and can be changed from the ⚙ menu. To add a language, copy `lang/en.json`, translate the values, and add the code to `detect_lang()` and to the language list in `server.py`.

## Structure

```text
HD2-Macro-Pad/
├── server.py
├── requirements.txt
├── README.md
├── lang/
│   ├── en.json
│   ├── es.json
│   ├── fr.json
│   └── pt.json
├── docs/
│   ├── en/
│   ├── fr/
│   └── pt/
└── web/
    ├── index.html
    ├── main.js
    ├── style.css
    └── icons/
        ├── Eagle_Airstrike_Stratagem_Icon_Background.svg
        ├── Orbital_Laser_Stratagem_Icon_Background.svg
        └── ...
```
