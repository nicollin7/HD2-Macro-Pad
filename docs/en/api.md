# 🔌 API

🌐 **English** | [Français](../fr/api.md) | [Português](../pt/api.md)

The Flask server exposes a local HTTP API.

## `GET /`

Serves the frontend located at:

```text
web/index.html
```

## `GET /icons/<filename>`

Serves an SVG icon located in:

```text
web/icons/
```

## `GET /lang`

Returns the web interface strings for the language currently selected on the server (from `lang/<code>.json`).

## `POST /stratagem/<name>`

Executes the key sequence of the given Stratagem.

### Parameters

`name` is the internal key of the Stratagem.

Example:

```text
eagle_airstrike
```

or:

```text
orbital_laser
```

### Success response

HTTP `200`:

```json
{
  "ok": true,
  "stratagem": "eagle_airstrike"
}
```

### Error response

HTTP `404`:

```json
{
  "error": "Stratagem nao encontrado"
}
```

### Example

```bash
curl -X POST http://192.168.1.105:5000/stratagem/orbital_laser
```
