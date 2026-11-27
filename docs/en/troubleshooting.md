# 🛠️ Troubleshooting

🌐 **English** | [Français](../fr/troubleshooting.md) | [Português](../pt/troubleshooting.md)

## The server closes when moving the mouse to a screen corner

Make sure that:

```python
pyautogui.FAILSAFE = False
```

is set in `server.py`.

This setting is already included in the project.

## The device (phone or tablet) cannot reach the server

Check:

1. That the PC and the phone or tablet are on the same Wi-Fi network.
2. The PC's IPv4 address with `ipconfig`.
3. That the address opened on the phone or tablet includes port `5000`.

Example:

```text
http://192.168.1.105:5000
```

## The Stratagem is not executed in the game

The game must be in focus, meaning it must be the active window on the PC.

Click the game window before using the panel.

## The icon does not show up

If there is a `404` error, check that:

- The SVG file exists in `web/icons/`.
- The file name matches the mapping used in `index.html`.

## Keys registered outside the game

`pyautogui` simulates keys globally on the system.

Minimize other windows or play in full screen to reduce the chance of the inputs being received by another application.

## Non-QWERTY keyboards (AZERTY, etc.)

Sequences are sent with the W/A/S/D keys. If your keyboard layout or your in-game bindings use other keys for the Stratagem directions (for example ZQSD on AZERTY), the inputs may not match. Check the Stratagem direction bindings in the game options, or temporarily switch Windows to a QWERTY layout (Win + Space).
