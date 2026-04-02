# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Biblioteca de sprites pixel art para juegos 2D. Colección de assets gráficos (PNG) organizados por categoría: personajes, enemigos, items, power-ups, munición, efectos y entornos.

## Estructura

- **Raíz**: 40 PNGs con sprites en formato "sheet" horizontal para animaciones
- **Categorías**: player, enemy, boss, item/powerup, bullet, effect, environment
- **Escala recomendada**: 16x16 a 128x128 según tipo

## Uso con Game Engines

```python
# Pygame
import pygame
sprite = pygame.image.load('player.png')
sprite = pygame.transform.scale(sprite, (64, 64))
screen.blit(sprite, (x, y))
```

Para Unity, Godot, Phaser, Construct — importar PNG directamente.

## Notas Técnicas

- Formato: PNG con transparencia
- Estilo: Pixel Art 16-bit
- Sprites animados: frames en sheet horizontal (frame1|frame2|frame3...)
- Ver README.md para tabla completa de tamaños recomendados por tipo

## Agregar Nuevos Sprites

1. Agregar PNG en raíz
2. Documentar en README.md con nombre y descripción
3. Mantener convención de nombres: `tipo_subtipo.png` o `tipo_anim.png`
