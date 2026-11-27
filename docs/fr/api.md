# 🔌 API

🌐 [English](../en/api.md) | **Français** | [Português](../pt/api.md)

Le serveur Flask expose une API HTTP locale.

## `GET /`

Sert l'interface située dans :

```text
web/index.html
```

## `GET /icons/<filename>`

Sert une icône SVG située dans :

```text
web/icons/
```

## `GET /lang`

Renvoie les textes de l'interface web dans la langue actuellement choisie sur le serveur (depuis `lang/<code>.json`).

## `POST /stratagem/<name>`

Exécute la séquence de touches du Stratagème indiqué.

### Paramètres

`name` est la clé interne du Stratagème.

Exemple :

```text
eagle_airstrike
```

ou :

```text
orbital_laser
```

### Réponse en cas de succès

HTTP `200` :

```json
{
  "ok": true,
  "stratagem": "eagle_airstrike"
}
```

### Réponse en cas d'erreur

HTTP `404` :

```json
{
  "error": "Stratagem nao encontrado"
}
```

Le message d'erreur est renvoyé tel quel par le serveur (en portugais).

### Exemple

```bash
curl -X POST http://192.168.1.105:5000/stratagem/orbital_laser
```
