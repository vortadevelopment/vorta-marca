# Vorta · actualización del kit de marca

De aquí toman su versión nueva las copias instaladas del kit de marca de Vorta (en Claude, Claude Code, Cursor y Codex).

- `kit/manifest.json` es la lista de archivos de la versión vigente, con la huella de cada uno.
- `kit/manifest.sig` es su firma. Una copia instalada solo acepta una lista firmada con la llave de Vorta.
- `kit/f/` guarda cada archivo, nombrado por su huella.

Esta carpeta no se edita a mano. Se genera desde el kit:

```
node tools/publicar.mjs <esta carpeta>
```

y se sube con un commit. Al publicarse, cada copia instalada baja solo lo que cambió la próxima vez que se abre.
