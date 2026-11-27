![ ](https://systemartins.com.br/items_v2/assets/Gemini_Generated_Image_novy9hnovy9hnovy.jpg)
# 🎮 HD2 Macro Pad

🌐 [English](README.md) | **Français** | [Português](README.pt.md)

Un panneau web qui permet d'utiliser votre téléphone comme manette auxiliaire pour les **Stratagèmes de Helldivers 2**.

L'outil a été conçu avant tout pour l'**accessibilité**, pour les personnes ayant une difficulté motrice, cognitive ou une autre limitation qui rend plus difficile la mémorisation et l'exécution rapide des séquences de Stratagèmes.

> Le but n'est pas de rendre le jeu plus facile, mais de rendre le jeu plus accessible.

![ ](https://i.ibb.co/RGDPDrts/Sem-T-tulo-1.png)

## ✨ Fonctionnalités

- Contrôle des Stratagèmes depuis un téléphone ou une tablette
- Loadout de 11 emplacements
- Recherche de Stratagèmes
- Glisser-déposer sur ordinateur et sur mobile
- Exécution des séquences de touches sur le PC
- Loadout sauvegardé dans le navigateur
- Interface web accessible sur le réseau local
- Disponible en 4 langues (portugais, anglais, espagnol et français)

## ⚙️ Fonctionnement

Le serveur Flask tourne sur le PC et met à disposition une interface web sur le réseau local. L'appareil (téléphone ou tablette) ouvre cette interface et, lorsque vous sélectionnez un Stratagème, le serveur simule la séquence de touches sur le PC grâce à `pyautogui`.

## 🚀 Installation rapide

1) Téléchargez la dernière version depuis l'onglet [Releases](https://github.com/vanderson-azevedo/HD2-Macro-Pad/releases) ici sur GitHub.

2) Lancez l'application sur votre ordinateur. Elle ouvre une fenêtre qui affiche l'**ADRESSE DE CONNEXION** à saisir dans le navigateur de votre appareil (téléphone ou tablette).

3) Ensuite, sur l'appareil (téléphone ou tablette), ouvrez l'adresse indiquée par le serveur, par exemple :

![ ](https://i.ibb.co/nMNfQvb8/12-ABA73-B-BF62-415-F-BD87-CF3-C71-A65-FC2.png)

> [!IMPORTANT]
> L'appareil (téléphone ou tablette) et le SERVEUR (PC) doivent être connectés au même réseau local.

La langue de l'application suit celle de Windows (portugais, espagnol, français, sinon anglais) et peut être changée avec le bouton ⚙ de la fenêtre du serveur.

> [!NOTE]
> Clavier AZERTY : l'outil détecte automatiquement un clavier AZERTY et envoie alors Z/Q/S/D au lieu de W/A/S/D. Vous pouvez aussi choisir QWERTY ou AZERTY avec le bouton ⚙. Voir la [résolution des problèmes](docs/fr/troubleshooting.md#clavier-azerty).

## 📖 Documentation

- [Installation](docs/fr/installation.md)
- [Utilisation](docs/fr/usage.md)
- [Interface](docs/fr/interface.md)
- [Stratagèmes disponibles](docs/fr/stratagems.md)
- [API](docs/fr/api.md)
- [Détails techniques](docs/fr/technical.md)
- [Résolution des problèmes](docs/fr/troubleshooting.md)

## ⚖️ Licence et conditions

- [CLUF (EULA)](EULA.fr.md)
- [Avertissement légal](DISCLAIMER.fr.md)
- [Mentions relatives aux tiers](THIRD-PARTY-NOTICES.fr.md)
- [Licence du code](LICENSE)

## ⚠️ Avertissement

Ce projet est **un projet de fan, non officiel**, sans affiliation, soutien ni approbation d'Arrowhead Game Studios ou de Sony Interactive Entertainment.

Consultez l'[Avertissement légal](DISCLAIMER.fr.md) et les [Mentions relatives aux tiers](THIRD-PARTY-NOTICES.fr.md) pour plus d'informations.

---

> Développé avec 💖 par **Vanderson Azevedo** pour la Super-Terre !
