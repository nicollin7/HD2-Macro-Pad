# 🚀 Installation

🌐 **English** | [Français](../fr/installation.md) | [Português](../pt/installation.md)

## Prerequisites

- Python 3.8+
- Windows PC running Helldivers 2
- Phone, tablet or other device on the same local network as the PC

## 1. Clone the repository

```bash
git clone https://github.com/vanderson-azevedo/HD2-Macro-Pad.git
cd HD2-Macro-Pad
```

Or download the ZIP directly from the Releases page and extract it to any folder.

## 2. Install the dependencies

```bash
pip install -r requirements.txt
```

## 3. Find the PC's local IP address

On Windows:

```bash
ipconfig
```

Look for the IPv4 address of the active network interface, for example:

```text
192.168.1.105
```

## 4. Start the server

```bash
python server.py
```

The server window shows an address similar to:

```text
CONNECTION ADDRESS: <YOUR_LOCAL_IP>:5000
```

## 5. Open it on your phone or tablet

Open the browser on the device (phone or tablet) and go to:

```text
http://192.168.1.105:5000
```

Replace the IP with the address shown by the server.

> [!IMPORTANT]
> The device (phone or tablet) and the SERVER (PC) must be connected to the same local network.
