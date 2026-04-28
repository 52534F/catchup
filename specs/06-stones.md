# Functional Specification: Rolling and Falling Stones

## Overview
Implement stones that fall from the sky and roll on the ground, crushing both the player and zombies on contact.

## Requirements

### 1. Stone Class
Create `src/entities/Stone.js` extending `Phaser.Physics.Arcade.Sprite`

### 2. Stone Types
- **Falling stone**: Spawns above screen, falls with gravity
- **Rolling stone**: After hitting ground, rolls horizontally (bounces/slows down)
- Size variants: Small (24x24), Medium (32x32), Large (48x48)

### 3. Physics Behavior
- **Falling**: Affected by gravity, falls straight down
- **Rolling**: Moves horizontally after hitting ground, gradually slows due to friction
- **Bounce**: Small bounce when hitting ground (bounce: 0.3-0.5)
- **Lifetime**: Disappears after X seconds or when off-screen

### 4. Collision Effects
When stone contacts:
- **Player**: Player takes damage (lose 1 life) or dies (depending on design)
- **Zombie**: Zombie gets crushed (die), +1 coin
- **Other stones**: Maybe bounce off or ignore?
- **Spike wall**: Stone stops or breaks?

### 5. Spawning
- Spawn from wave system (WaveManager)
- Spawn above screen at random x-positions
- Spawn rate increases with waves
- Size/density increases with difficulty

### 6. Visuals
- Use SVG from SVGGenerator (detailed stone with texture)
- Rotation animation when rolling
- "Crush" effect when hitting something
- Particle effect on impact (optional)

### 7. Sound Effects
- `stone-fall.wav` - stone falling (whoosh)
- `stone-roll.wav` - stone rolling on ground
- `stone-crush.wav` - when stone crushes something
- `stone-hit.wav` - when stone hits ground

### 8. Multiple Stones
- Handle multiple stones on screen simultaneously
- Use `Phaser.Physics.Arcade.Group` for efficient management
- Recycle stones (object pooling) for performance

## Acceptance Criteria
- [ ] Stones fall from above with gravity
- [ ] Stones roll on ground after impact
- [ ] Stones crush player on contact (player takes damage)
- [ ] Stones crush zombies on contact (zombie dies, +1 coin)
- [ ] Stone physics feel realistic (bounce, friction)
- [ ] Stones disappear when off-screen or after lifetime
- [ ] Multiple stones can exist simultaneously
- [ ] Animations and sound effects work
- [ ] Spawning works via WaveManager

## Dependencies
- Spec: 01-project-setup.md, 02-svg-assets.md, 03-player.md, 04-physics-platforms.md, 05-zombies.md

## Created
2026-04-28
