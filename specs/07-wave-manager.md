# Functional Specification: Wave Manager

## Overview
Implement a wave system that spawns stones and zombies in waves, tracks progress, and triggers special events (like spike wall) after certain conditions are met.

## Requirements

### 1. Wave System Logic
- Track waves for stones and zombies separately
- **Stone waves**: 5 waves of stones, increasing difficulty
- **Zombie waves**: 2 zombies (can be spread across waves)
- **Trigger**: After 5 stone waves AND 2 zombies killed → spawn Spike Wall

### 2. Wave Progression
```
Wave 1-5: Stones (increasing count per wave)
  Wave 1: 3 stones
  Wave 2: 5 stones
  Wave 3: 7 stones
  Wave 4: 9 stones
  Wave 5: 12 stones
  
Zombies: Spawn 2 zombies total (can be during stone waves)
  Zombie 1: After wave 2 or 3
  Zombie 2: After wave 4 or 5

After 5 stone waves AND 2 zombies killed:
  → Spawn Spike Wall (left or right side)
```

### 3. Wave Events
- **Start wave**: Trigger spawn sequence
- **End wave**: All stones destroyed or off-screen
- **Between waves**: Short pause (2-3 seconds)
- **Spike Wall spawn**: After condition met, spawn on left OR right side randomly

### 4. Tracking
- `stonesDestroyed` count
- `zombiesKilled` count
- Current wave number
- Display in HUD: "Wave 3/5 (Stones)" and "Zombies: 1/2"

### 5. Spike Wall Spawn
- Spawns on left OR right side of screen (random choice)
- Moves toward center slowly
- Kills zombies on contact
- Kills player on contact (or damages?)
- Wall visible as SVG from SVGGenerator

### 6. Integration with Entities
- Tell Stone.js and Zombie.js to spawn
- Receive callbacks when stone destroyed or zombie killed
- Update wave progress

### 7. Difficulty Scaling
- Stones spawn faster in later waves
- Stones larger/more dangerous in later waves
- Zombies maybe faster in later waves

## Acceptance Criteria
- [ ] Waves spawn correct number of stones
- [ ] Zombies spawn at correct times
- [ ] Wave progression tracks correctly
- [ ] HUD displays wave info accurately
- [ ] Spike Wall spawns after 5 stone waves + 2 zombies killed
- [ ] Spike Wall moves and kills correct entities
- [ ] Between-wave pauses work
- [ ] Callbacks from entities update wave state

## Dependencies
- Spec: 01-project-setup.md, 05-zombies.md, 06-stones.md

## Created
2026-04-28
