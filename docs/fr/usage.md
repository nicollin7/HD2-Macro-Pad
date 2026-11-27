# 🎮 Utilisation

🌐 [English](../en/usage.md) | **Français** | [Português](../pt/usage.md)

## Composer votre loadout

Le panneau comporte **11 emplacements** de loadout :

- 7 emplacements sur la ligne du haut
- 4 emplacements sur la ligne du bas

### Glisser depuis la liste

**Ordinateur :** cliquez sur une carte et faites-la glisser sur un emplacement.

**Mobile :** appuyez longuement (environ 350 ms) sur une carte jusqu'au début du glissement, puis déplacez-la vers l'emplacement voulu.

### Choisir depuis l'emplacement

1. Touchez un emplacement vide.
2. La fenêtre de recherche s'ouvre.
3. Tapez le nom du Stratagème.
4. Touchez le résultat voulu.

## Déclencher un Stratagème

Touchez n'importe quel emplacement rempli.

Le serveur exécute la séquence de touches correspondante sur le PC.

> ⚠️ Le jeu doit avoir le focus sur le PC au moment du déclenchement. Le serveur simule les touches de façon globale avec `pyautogui`.

### Raccourcis clavier sur le PC

Certains emplacements peuvent aussi être déclenchés depuis le clavier du PC : **F9, F10, F11** pour les trois premiers emplacements du haut et **F5 à F8** pour la ligne du bas.

## Retirer un Stratagème

Touchez le bouton **✕** situé dans le coin supérieur droit de l'emplacement rempli.

## Garder l'écran allumé

Dès votre première touche, la page garde l'écran du téléphone ou de la tablette allumé tant qu'elle est ouverte (Screen Wake Lock si disponible, sinon une minuscule vidéo muette invisible). Si l'écran s'éteint quand même, augmentez le délai de mise en veille dans les réglages de l'appareil.

## Sauvegarde

Le loadout est sauvegardé automatiquement dans le `localStorage` du navigateur, ce qui permet de le conserver d'une session à l'autre.
