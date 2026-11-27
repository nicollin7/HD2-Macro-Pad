# 🎮 How to use

🌐 **English** | [Français](../fr/usage.md) | [Português](../pt/usage.md)

## Building your loadout

The panel has **11 loadout slots**:

- 7 slots on the top row
- 4 slots on the bottom row

### Drag from the list

**Desktop:** click and drag a card onto a slot.

**Mobile:** press and hold a card for about 350 ms until dragging starts, then move it to the slot you want.

### Pick from the slot

1. Tap an empty slot.
2. The search modal opens.
3. Type the Stratagem name.
4. Tap the result you want.

## Firing a Stratagem

Tap any filled slot.

The server will execute the matching key sequence on the PC.

> ⚠️ The game must be in focus on the PC when you fire. The server simulates keys globally using `pyautogui`.

### PC hotkeys

Some slots can also be fired from the PC keyboard: **F9, F10, F11** for the first three top slots and **F5 to F8** for the bottom row.

## Removing a Stratagem

Tap the **✕** button in the top-right corner of a filled slot.

## Keeping the screen awake

After your first tap, the page keeps the phone or tablet screen on while it is open (Screen Wake Lock when available, otherwise a tiny invisible muted video). If the screen still turns off, increase the screen timeout in the device settings.

## Persistence

The loadout is saved automatically in the browser's `localStorage`, so your setup is kept between sessions.
