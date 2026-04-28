# Functional Specification: Physics and Platforms

## Overview
Set up Arcade Physics for the game world, create platforms/ground, and handle collisions between player, platforms, and other objects.

## Requirements

### 1. Physics World Configuration
- Use Phaser Arcade Physics (already in config)
- Gravity: {y: 300} global, can be overridden per object
- Set world bounds based on level dimensions
- Debug mode available (configurable)

### 2. Platform Creation
- Platforms defined in level data (JSON or JS object)
- Each platform: {x, y, width, height, texture}
- Create as `Phaser.Physics.Arcade.StaticGroup` or individual bodies
- Use SVG ground texture from SVGGenerator

### 3. Level Terrain
- Path goes up and down through mountains and valleys
- Multiple levels (height variation)
- Slopes? (Arcade Physics doesn't support slopes natively - use stairs or accept vertical drops)
- Decorate with mountains in background (visual only, no collision)

### 4. Collisions
- Player collides with platforms (ground layer)
- Zombies collide with platforms
- Stones collide with platforms (bounce/stop)
- Spike wall collides with world bounds or platforms

### 5. Level Bounds
- Left/right bounds: Prevent player from going backwards (or allow?)
- Bottom bound: Death if fallen off (respawn)
- Top bound: Stones can spawn above screen

### 6. Camera
- Camera follows player
- Camera bounds match level dimensions
- Camera zoom/lerp for smooth following

### 7. Checkpoints
- Optional: Place checkpoints along the path
- On death: respawn at last checkpoint
- Visual indicator for checkpoint

## Acceptance Criteria
- [ ] Platforms render correctly from level data
- [ ] Player collides with platforms properly
- [ ] Physics feel solid (no falling through, proper bounce)
- [ ] Camera follows player smoothly
- [ ] Level bounds work correctly
- [ ] Multiple platform types usable (ground, floating, etc.)

## Dependencies
- Spec: 01-project-setup.md, 02-svg-assets.md, 03-player.md

## Created
2026-04-28
