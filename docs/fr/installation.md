# 🚀 Installation

🌐 [English](../en/installation.md) | **Français** | [Português](../pt/installation.md)

## Prérequis

- Python 3.8+
- PC sous Windows avec Helldivers 2
- Téléphone, tablette ou autre appareil sur le même réseau local que le PC

## 1. Cloner le dépôt

```bash
git clone https://github.com/vanderson-azevedo/HD2-Macro-Pad.git
cd HD2-Macro-Pad
```

Vous pouvez aussi télécharger le ZIP directement depuis la page Releases et l'extraire dans le dossier de votre choix.

## 2. Installer les dépendances

```bash
pip install -r requirements.txt
```

## 3. Trouver l'adresse IP locale du PC

Sous Windows :

```bash
ipconfig
```

Repérez l'adresse IPv4 de l'interface réseau active, par exemple :

```text
192.168.1.105
```

## 4. Lancer le serveur

```bash
python server.py
```

La fenêtre du serveur affiche une adresse semblable à :

```text
ADRESSE DE CONNEXION : <VOTRE_IP_LOCALE>:5000
```

## 5. Ouvrir l'interface sur le téléphone ou la tablette

Ouvrez le navigateur de l'appareil (téléphone ou tablette) et allez à :

```text
http://192.168.1.105:5000
```

Remplacez l'IP par l'adresse affichée par le serveur.

> [!IMPORTANT]
> L'appareil (téléphone ou tablette) et le SERVEUR (PC) doivent être connectés au même réseau local.
