# 🛠️ Résolution des problèmes

🌐 [English](../en/troubleshooting.md) | **Français** | [Português](../pt/troubleshooting.md)

## Le serveur se ferme quand la souris va dans un coin de l'écran

Vérifiez que :

```python
pyautogui.FAILSAFE = False
```

est bien défini dans `server.py`.

Ce réglage est déjà prévu dans le projet.

## L'appareil (téléphone ou tablette) n'arrive pas à joindre le serveur

Vérifiez :

1. Que le PC et le téléphone ou la tablette sont sur le même réseau Wi-Fi.
2. L'adresse IPv4 du PC avec `ipconfig`.
3. Que l'adresse ouverte sur le téléphone ou la tablette contient bien le port `5000`.

Exemple :

```text
http://192.168.1.105:5000
```

## Le Stratagème ne se déclenche pas dans le jeu

Le jeu doit avoir le focus, c'est-à-dire être la fenêtre active sur le PC.

Cliquez dans la fenêtre du jeu avant d'utiliser le panneau.

## L'icône ne s'affiche pas

En cas d'erreur `404`, vérifiez que :

- Le fichier SVG existe dans `web/icons/`.
- Le nom du fichier correspond au nom utilisé dans `index.html`.

## Des touches sont envoyées en dehors du jeu

`pyautogui` simule les touches de façon globale sur le système.

Réduisez les autres fenêtres ou jouez en plein écran pour limiter le risque que les commandes soient reçues par une autre application.

## Clavier AZERTY

Les séquences sont envoyées avec les touches W/A/S/D. Sur un clavier AZERTY, le jeu utilise souvent ZQSD pour les directions des Stratagèmes, et les commandes peuvent alors ne pas correspondre.

Deux solutions possibles :

1. Dans les options du jeu, vérifiez les touches associées aux directions des Stratagèmes (haut, gauche, bas, droite).
2. Basculez temporairement Windows en disposition QWERTY (Win + Espace) pendant que vous jouez.
