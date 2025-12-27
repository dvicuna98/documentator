# Documentator

Knowledge base indexada para buscar documentación de frameworks rápidamente.

## Uso

Cuando necesites información sobre Flame Engine:
1. Dime: "busca en la doc de Flame sobre [tema]"
2. Leo `flame/_map.json` (~50 tokens) → encuentro la categoría
3. Leo solo el archivo JSON específico (~80 tokens)
4. Te doy el URL exacto

## Estructura

```
flame/
└── 1.33.0/
    ├── _map.json          # Mapa principal
    ├── core.json          # FlameGame, lifecycle
    ├── components.json    # Sprites, animations
    ├── inputs.json        # Tap, drag, keyboard
    ├── collision.json     # Hitboxes, raycast
    ├── camera.json        # Viewport, zoom
    ├── effects.json       # Move, rotate, scale
    ├── rendering.json     # Images, particles
    ├── layout.json        # Row, Column, Align
    ├── router.json        # Navigation, overlays
    ├── other.json         # Debug, utils
    └── bridge_packages.json
```

## Frameworks indexados

| Framework | Versión | Actualizado |
|-----------|---------|-------------|
| Flame Engine | 1.33.0 | 2025-12-27 |

## Versionamiento

Cuando Flame actualice, puedes:
1. Crear carpeta `flame-1.33.0/` con los archivos actuales
2. Actualizar `flame/` con la nueva versión
3. Mantener historial en Git
