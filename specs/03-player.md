# Functional Specification: Player Class

## Overview
Implement the player character (inventor) with keyboard controls, physics, lives system (3 lives), and coin collection.

## Requirements

### 1. Player Class Structure
Create `src/entities/Player.js` extending `Phaser.Physics.Arcade.Sprite`

### 2. Controls
- **Left/Right movement**: Arrow keys (← →)
- **Jump**: Spacebar
- **Side-jump**: Arrow key + Spacebar (hold both) → jump in that direction
- **High jump**: Hold spacebar longer for higher jump (or separate mechanic)

### 3. Physics Properties
- Gravity: 300 (from game config)
- Bounce: 0.1
- Collide with world bounds: false (will be limited by level bounds)
- Drag/friction for stopping

### 4. Lives System (3 Lives)
- Player starts with 3 lives (`this.lives = 3`)
- Display hearts in HUD: ❤️❤️❤️
- On hit (zombie contact or stone hit):
  - Lose 1 life
  - Player flashes/blinks (invincibility frames for 1 second)
  - Respawn at last checkpoint or level start
- On 0 lives: Trigger DeathScene

### 5. Coin Collection
- Coins tracked per level and total
- +1 coin when:
  - Zombie gets crushed by stone (not by player jumping on it)
  - Stone gets crushed (if applicable)
- Display coin count in HUD

### 6. Animations
- Walking left/right (use SVGGenerator frames)
- Jumping
- Idle
- Hurt/death (optional)

### 7. Methods
- `update()` - called each frame, handles input
- `jump()` - normal jump
- `sideJump(direction)` - directional jump
- `highJump()` - higher jump (hold space)
- `takeDamage()` - lose life, invincibility frames
- `die()` - trigger death sequence
- `addCoin()` - +1 coin
- `respawn()` - respawn at checkpoint

### 8. Sound Effects
- Play `jump.wav` on jump
- Play `hurt.wav` on damage (if we add that)
- Play `coin.wav` on coin collect (if player collects coins directly)

## Acceptance Criteria
- [ ] Player moves left/right with arrow keys
- [ ] Player jumps with spacebar
- [ ] Side-jump works (arrow + space)
- [ ] High jump implemented
- [ ] 3 lives displayed and tracked
- [ ] Damage reduces lives, grants invincibility frames
- [ ] Coin count tracked and displayed
- [ ] Animations play correctly
- [ ] Physics feel responsive

## Dependencies
- Spec: 01-project-setup.md, 02-svg-assets.md

## Created
2026-04-28
