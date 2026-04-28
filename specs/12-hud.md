# Functional Specification: HUD (Head-Up Display)

## Overview
Implement the HUD that shows player status, game progress, and other relevant information during gameplay.

## Requirements

### 1. HUD Elements
Display the following during LevelScenes:

**Player Status**:
- Lives: ❤️❤️❤️ (3 hearts, filled/empty based on current lives)
- Coins: 🪙 X (current coins for this level)

**Game Progress**:
- Wave info: "Wave 3/5 (Stones)" and "Zombies: 1/2"
- Level name/number: "Nivå 1: Fjellets fot"

**Optional**:
- Score (if different from coins)
- Timer (level completion time)

### 2. HUD Implementation
Create HUD as part of LevelScene or as a separate scene rendered on top:

**Option A: Part of LevelScene**
```javascript
create() {
  this.hud = this.add.container(0, 0);
  this.livesText = this.add.text(10, 10, '❤️❤️❤️', { fontSize: '24px' });
  this.coinText = this.add.text(10, 40, '🪙 0', { fontSize: '18px' });
  this.waveText = this.add.text(10, 70, 'Wave 1/5', { fontSize: '18px' });
  this.hud.add([this.livesText, this.coinText, this.waveText]);
}
```

**Option B: Separate HUD Scene (recommended for complex HUD)**
- Create `HUDScene` that is always on top
- Use `this.scene.launch('HUD')` to start it
- Share data via registry or events

### 3. HUD Updates
Update HUD elements when:
- Player takes damage → update lives display
- Coin earned → update coin count
- Wave changes → update wave text
- Zombie killed → update zombie count

Use events or direct references:
```javascript
// In Player.js
this.scene.events.emit('player-damaged', this.lives);

// In HUDScene
this.scene.events.on('player-damaged', (lives) => {
  this.updateLives(lives);
});
```

### 4. HUD Style
- Use clear, readable fonts
- Position at top-left (or top with some padding)
- Semi-transparent background behind text (optional)
- Scale with game/camera (fixed to camera)

### 5. HUD in Death/Complete Scenes
- DeathScene and LevelCompleteScene have their own UI (not the Level HUD)
- Show final stats (coins collected, time, etc.)

## Acceptance Criteria
- [ ] Lives displayed correctly (❤️❤️❤️)
- [ ] Coins displayed and update in real-time
- [ ] Wave info displayed and updates
- [ ] Level name displayed
- [ ] HUD fixed to camera (doesn't scroll with world)
- [ ] Updates happen immediately when game state changes
- [ ] HUD visually appealing and readable

## Dependencies
- Spec: 03-player.md, 07-wave-manager.md, 08-coin-system.md, 10-scenes.md

## Created
2026-04-28
