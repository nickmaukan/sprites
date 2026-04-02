# 🎮 SPRITES - Colección de Assets para Juegos

Biblioteca de sprites, iconos y assets gráficos para desarrollo de juegos 2D.

## 📋 Descripción

Colección de sprites pixel art y assets para crear juegos retro y modernos. Incluye personajes, enemigos, items, efectos y más.

## 🎨 Contenido

### Personajes
- `player.png` - Protagonista principal
- `player_anim.png` - Sprite animado del jugador

### Enemigos
- `boss.png` - Jefe/Boss principal
- `boss_anim.png` - Animación del boss
- `enemy_1.png` - Enemigo tipo 1
- `enemy_2.png` - Enemigo tipo 2
- `enemy_3.png` - Enemigo tipo 3
- `demon_anim.png` - Demonio animado
- `slime_anim.png` - Slime animado

### Items y Power-ups
- `coin.png` - Moneda collectible
- `coin_anim.png` - Moneda animada
- `heart.png` - Vida/Health
- `shield.png` - Escudo
- `shield_item.png` - Item escudo
- `powerup_*.png` - Various power-ups:
  - `powerup_damage.png` - +Daño
  - `powerup_health.png` - +Vida
  - `powerup_rapid.png` - +Velocidad disparo
  - `powerup_shield.png` - Escudo
  - `powerup_speed.png` - +Velocidad
  - `powerup_spread.png` - Disparo triple

### Munición
- `bullet_player.png` - Bala del jugador
- `bullet_enemy.png` - Bala enemiga
- `bullets.png` - Sheet de balas
- `ammo.png` - Munición

### Efectos
- `explosion_anim.png` - Animación de explosión

### Entornos
- `door.png` - Puerta/Nivel siguiente

## 📦 Formato

- **Formato**: PNG con transparencia
- **Estilo**: Pixel Art
- **Paleta**: 16-bit / 256 colores
- **Escala**: Variable (recomendado 16x16 a 64x64)

## 🔧 Uso

### Game Engines Soportados
- **Unity** - Importar directamente
- **Godot** - Arrastrar a proyecto
- **Pygame** - Cargar con `pygame.image.load()`
- **Phaser** - `this.load.spritesheet()`
- **Construct** - Importar como sprite

### Ejemplo Python/Pygame

```python
import pygame

# Cargar sprite
player_sprite = pygame.image.load('player.png')

# Escalar si necesario
player_sprite = pygame.transform.scale(player_sprite, (64, 64))

# Dibujar
screen.blit(player_sprite, (x, y))
```

### Ejemplo Godot

```
# Arrastrar PNG al proyecto
# Crear Sprite2D
# Asignar texture
```

## 📐 Guía de Tamaño

| Tipo | Tamaño Recomendado |
|------|-------------------|
| Personaje principal | 32x32 - 64x64 |
| Enemigos pequeños | 16x16 - 32x32 |
| Bosses | 64x64 - 128x128 |
| Items | 16x16 - 32x32 |
| Power-ups | 24x24 - 48x48 |

## 🎭 Animaciones

Los sprites animados usan el formato "sheet" (horizontal):

```
[Frame1][Frame2][Frame3][Frame4]
```

Cantidad de frames por animación:
- Caminar: 4-8 frames
- Ataque: 3-6 frames
- Idle: 2-4 frames
- Muerte: 4-6 frames

## 🤝 Contribuir

¿Tienes sprites para agregar? 
1. Fork
2. Agregar sprites en PNG
3. Documentar en este README
4. PR

## 📄 Licencia

**Creative Commons Attribution** - Puedes usar estos sprites en proyectos comerciales y no comerciales, dando crédito.

## 👨‍💻 Autor

**Mauri Esp** - [@Maukanx](https://t.me/Maukanx)

## 🔗 Enlaces

- 🎮 [Proyectos de Juegos](https://github.com/nickmaukan)
- 🕹️ [Game Dev AI Research](https://github.com/nickmaukan/autonomous-system)
