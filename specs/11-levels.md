# Functional Specification: Level Design (3 Levels)

## Overview
Design and implement 3 levels with increasing difficulty, unique layouts, and progressive introduction of game mechanics.

## Requirements

### 1. Level 1: "Fjellets fot" (Foot of the Mountain)
**Difficulty**: Easy (tutorial-like)
**Layout**:
- Simple path through a valley
- Mostly flat terrain with slight elevation changes
- 1 castle with 1 simple monster (or just zombies)
- Few platforms, easy jumps

**Enemies**:
- 2 zombies total (spread across waves)
- Stone waves: 5 waves (3, 5, 7, 9, 12 stones)
- No spike wall? Or delayed trigger?

**Visuals**:
- Green valley, blue sky
- Simple mountains in background
- 1 castle (decorative, maybe enterable)

**Objectives**:
- Introduce movement and jumping
- Introduce zombies and stones
- Collect coins
- Reach the end of the level

### 2. Level 2: "Fjellpasset" (The Mountain Pass)
**Difficulty**: Medium
**Layout**:
- More rugged terrain (more elevation changes)
- Multiple platforms at different heights
- 2 castles with monsters
- Some areas require precise jumping

**Enemies**:
- 4 zombies total
- Stone waves: More stones, faster spawn
- Spike wall triggers after 5 waves + 2 zombies killed

**Visuals**:
- Rocky mountain pass, clouds
- More detailed mountains
- 2 castles with decorations

**Objectives**:
- Master movement and jumping
- Handle spike wall
- Navigate more complex terrain

### 3. Level 3: "Det forbudte stedet" (The Forbidden Place)
**Difficulty**: Hard
**Layout**:
- Complex route with many ups/downs
- Multiple paths? (optional)
- 3+ castles with toughest monsters
- Many platforms, requires skilled jumping

**Enemies**:
- 6+ zombies
- Large stones, faster spawn
- Frequent spike walls (left AND right)
- Tough monsters in castles

**Visuals**:
- Dark, scary atmosphere
- Dead trees, skulls, scary decorations
- 3+ castles with menacing appearance

**Objectives**:
- Survive the toughest challenges
- Defeat all monsters in castles
- Complete the game (or trigger "You won!" screen)

### 4. Level Data Format
Create `src/utils/LevelData.js` with structured data:

```javascript
const level1 = {
  name: 'Fjellets fot',
  width: 3200, // pixel width of level
  height: 600,
  backgroundColor: '#87ceeb', // sky blue
  platforms: [
    { x: 0, y: 500, width: 800, height: 32 }, // ground
    { x: 400, y: 400, width: 200, height: 32 }, // floating platform
    ...
  ],
  castles: [
    { x: 1500, y: 450, type: 'easy', monsters: 1 }
  ],
  zombieSpawns: [
    { x: 1000, delay: 5000 }, // spawn at x=1000 after 5 seconds
    { x: 2000, delay: 15000 }
  ],
  stoneWaves: [
    { count: 3, delay: 3000, stoneSize: 'small' },
    { count: 5, delay: 5000, stoneSize: 'medium' },
    ...
  ],
  spikeWallTrigger: { stones: 5, zombies: 2 },
  music: 'level1-music'
};
```

### 5. Level Progression
- Complete Level 1 → unlock Level 2
- Complete Level 2 → unlock Level 3
- Track completion in registry/localStorage

### 6. Checkpoints (Optional)
- Place checkpoints in longer levels
- On death: respawn at last checkpoint

## Acceptance Criteria
- [ ] 3 levels designed with unique layouts
- [ ] Level data structured and loadable
- [ ] Difficulty progression feels fair
- [ ] Visuals match theme for each level
- [ ] Enemies spawn according to design
- [ ] Level objectives clear to player
- [ ] Level progression works (unlocking)
- [ ] Transitions between levels smooth

## Dependencies
- Spec: 01-project-setup.md, 04-physics-platforms.md, 05-zombies.md, 06-stones.md, 07-wave-manager.md, 10-scenes.md

## Created
2026-04-28
