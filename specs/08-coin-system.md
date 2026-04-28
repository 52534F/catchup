# Functional Specification: Coin System

## Overview
Implement a coin system that starts at 0 coins and increases when zombies or stones are crushed. Coins are purely a score counter for now.

## Requirements

### 1. Coin Manager
Create `src/systems/CoinManager.js` to handle coin tracking.

### 2. Coin Logic
- **Starting coins**: 0
- **+1 coin when**:
  - A zombie is crushed by a stone (not by player jumping on it)
  - A stone is crushed (if applicable - maybe when it hits something and breaks?)
- **Display**: Show coin count in HUD: "🪙 X" or similar

### 3. Coin Tracking
- Per level: Reset when starting new level
- Total coins: Persistent across levels (or not? Design decision)
- Store in `localStorage` or game registry for persistence

### 4. Visual Feedback
- When coin earned: Small "+1" text animation at the location
- Coin counter in HUD updates immediately
- Optional: Coin sound effect (`coin.wav`)

### 5. Future Use
- Coins may be used for upgrades/purchases later
- Design CoinManager to be extensible

## Acceptance Criteria
- [ ] Coin count starts at 0
- [ ] +1 coin when zombie crushed by stone
- [ ] +1 coin when stone crushed (if applicable)
- [ ] Coin counter displays correctly in HUD
- [ ] Visual feedback (+1 animation) works
- [ ] Coin sound effect plays (if added)
- [ ] Coins persist correctly (per level or total)

## Dependencies
- Spec: 03-player.md, 05-zombies.md, 06-stones.md

## Created
2026-04-28
