![ ](https://systemartins.com.br/items_v2/assets/Gemini_Generated_Image_novy9hnovy9hnovy.jpg)
# 🎮 HD2 Macro Pad

🌐 **English** | [Français](README.fr.md) | [Português](README.pt.md)

A web panel that lets you use your phone as an auxiliary controller for **Helldivers 2 Stratagems**.

The tool was designed first and foremost for **accessibility**, for people with motor, cognitive or other impairments that make it harder to memorize and quickly input Stratagem sequences.

> The goal is not to make the game easier, but to make the game easier to access.

![ ](https://i.ibb.co/RGDPDrts/Sem-T-tulo-1.png)

## ✨ Features

- Control Stratagems from your phone or tablet
- Loadout with 11 slots
- Stratagem search
- Drag & Drop on desktop and mobile
- Key sequences executed on the PC
- Loadout saved in the browser
- Web interface available on the local network
- Available in 4 languages (Portuguese, English, Spanish and French)

## ⚙️ How it works

The Flask server runs on the PC and serves a web interface on the local network. The device (phone or tablet) opens that interface and, when you select a Stratagem, the server simulates the key sequence on the PC using `pyautogui`.

## 🚀 Quick install

1) Download the latest version from the [releases](https://github.com/vanderson-azevedo/HD2-Macro-Pad/releases) tab here on GitHub.

2) Run the application on your computer. It opens a window showing the **CONNECTION ADDRESS** to type into the browser of your device (phone or tablet).

3) Then, on the device (phone or tablet), open the address shown by the server, for example:

![ ](https://i.ibb.co/nMNfQvb8/12-ABA73-B-BF62-415-F-BD87-CF3-C71-A65-FC2.png)

> [!IMPORTANT]
> The device (phone or tablet) and the SERVER (PC) must be connected to the same local network.

The application language follows your Windows language (Portuguese, Spanish, French, otherwise English) and can be changed with the ⚙ button in the server window.

On AZERTY keyboards (ZQSD), the tool sends Z/Q/S/D instead of W/A/S/D. The layout is detected automatically and can also be chosen with the ⚙ button. See [Troubleshooting](docs/en/troubleshooting.md#azerty-keyboards-zqsd).

## 📖 Documentation

- [Installation](docs/en/installation.md)
- [How to use](docs/en/usage.md)
- [Interface](docs/en/interface.md)
- [Available Stratagems](docs/en/stratagems.md)
- [API](docs/en/api.md)
- [Technical details](docs/en/technical.md)
- [Troubleshooting](docs/en/troubleshooting.md)

## ⚖️ License and terms

- [EULA](EULA.en.md)
- [Disclaimer](DISCLAIMER.en.md)
- [Third-party notices](THIRD-PARTY-NOTICES.en.md)
- [Code license](LICENSE)

## ⚠️ Notice

This is a **fan-made, unofficial** project, with no affiliation, endorsement or approval from Arrowhead Game Studios or Sony Interactive Entertainment.

See the [Disclaimer](DISCLAIMER.en.md) and the [Third-party notices](THIRD-PARTY-NOTICES.en.md) for more information.

---

> Made with 💖 by **Vanderson Azevedo** for Super Earth!
