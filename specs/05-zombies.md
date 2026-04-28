# Functional Specification: Zombies

## Overview
Implement zombie enemies that move toward the player, die when crushed by stones or spike wall, and kill the player on contact.

## Requirements

### 1. Zombie Class
Create `src/entities/Zombie.js` extending `Phaser.Physics.Arcade.Sprite`

### 2. Behavior/AI
- **Movement**: Move toward player's x-position (follow player)
- **Speed**: Slower than player (configurable)
- **Detection**: Detect player within certain range (or always active)
- **Pathfinding**: Basic (follow player x, ignore platforms? Or simple platform awareness)

### 3. Death Conditions
Zombie dies when:
- Crushed by falling/rolling stone (overlap with stone → destroy both)
- Touches spike wall (spike wall moves, zombie touches → die)
- **NOT** crushed when player jumps on them (player jumps through, no damage to zombie)

### 4. Player Death
When zombie touches player:
- Player takes damage (lose 1 life) OR instant death (depending on design)
- Trigger zombie's "eating brain" animation/sequence
- If player has lives left: respawn with invincibility
- If no lives: trigger DeathScene

### 5. Visuals and Animation
- Use SVG from SVGGenerator (detailed zombie)
- Walking animation (2+ frames)
- Death/crushed animation
- Eating animation (when contacting player)

### 6. Spawning
- Spawn from wave system (WaveManager)
- Spawn from left or right side of screen
- Can spawn inside castles (special "monster" variant)

### 7. Sound Effects
- `zombie-groan.wav` - idle/groan sound (random intervals)
- `zombie-die.wav` - when crushed
- `zombie-eat.wav` - when eating player brain

### 8. Physics
- Collide with platforms (ground)
- Overlap with player (cause damage)
- Overlap with stones (die)
- Overlap with spike wall (die)

## Acceptance Criteria
- [ ] Zombies follow player horizontally
- [ ] Zombies collide with platforms properly
- [ ] Zombies die when hit by stones
- [ ] Zombies die when touching spike wall
- [ ] Zombies damage player on contact
- [ ] Player death by zombie works correctly
- [ ] Animations play correctly
- [ ] Sound effects trigger at appropriate times
- [ ] Zombies do NOT die when player jumps on them

## Dependencies
- Spec: 01-project-setup.md, 02-svg-assets.md, 03-player.md, 04-physics-platforms.md

## Created
2026-04-28
