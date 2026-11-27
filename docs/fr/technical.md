# 🧩 Détails techniques

🌐 [English](../en/technical.md) | **Français** | [Português](../pt/technical.md)

## Architecture

Le projet utilise :

- Python
- Flask
- PyAutoGUI
- Tkinter (fenêtre du serveur)
- HTML
- CSS
- JavaScript
- SVG

Le serveur Flask sert l'interface web et reçoit les requêtes des Stratagèmes.

## Exécution des touches

Chaque Stratagème est exécuté dans un thread séparé pour ne pas bloquer la réponse HTTP.

La séquence suit ce modèle :

```text
Ctrl (maintenu) → touche1 → touche2 → ... → Ctrl (relâché)
```

La touche maintenue (Ctrl par défaut) peut être changée dans la fenêtre du serveur avec le bouton **Capturer**.

Un délai de `0.1s` est appliqué entre les touches pour que le jeu enregistre correctement les commandes.

Réglages PyAutoGUI utilisés :

```python
pyautogui.FAILSAFE = False
pyautogui.PAUSE = 0
```

## Sauvegarde du loadout

Les emplacements sont sauvegardés dans le `localStorage` du navigateur.

Aucune base de données n'est nécessaire pour stocker le loadout.

## Glisser-déposer

| Plateforme | Comportement |
|---|---|
| Mobile | Appui long d'environ 350 ms pour commencer le glissement |
| Ordinateur | Mousedown pour commencer le glissement |

## Traductions

Les textes de l'interface se trouvent dans `lang/<code>.json` (`pt`, `en`, `es`, `fr`) :

- `gui` : textes de la fenêtre du serveur (Tkinter)
- `web` : textes de la page web, servis par `GET /lang`

La langue est détectée depuis Windows au démarrage et peut être changée depuis le menu ⚙. Pour ajouter une langue, copiez `lang/en.json`, traduisez les valeurs, puis ajoutez le code dans `detect_lang()` et dans la liste des langues de `server.py`.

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
