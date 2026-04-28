# Functional Specification: Testing

## Overview
Test the game to ensure all features work correctly, physics feel right, and there are no game-breaking bugs.

## Requirements

### 1. Testing Approach
- Manual playtesting (primary method for game development)
- Code review for critical systems
- Console logging for debugging
- Phaser physics debug mode (optional)

### 2. Test Checklist

**Controls and Movement**:
- [ ] Player moves left/right with arrow keys
- [ ] Player jumps with spacebar
- [ ] Side-jump works (arrow + space)
- [ ] High jump works (hold space)
- [ ] Player doesn't get stuck in platforms

**Physics and Collisions**:
- [ ] Player collides with platforms properly
- [ ] Zombies collide with platforms
- [ ] Stones fall and roll correctly
- [ ] Stones crush player on contact
- [ ] Stones crush zombies on contact
- [ ] Zombies damage player on contact
- [ ] Spike wall kills zombies and player

**Game Mechanics**:
- [ ] Lives decrease when player hit
- [ ] Invincibility frames work after damage
- [ ] Coins increment when zombie/stone crushed
- [ ] Wave system spawns correctly
- [ ] HUD updates in real-time
- [ ] Spike wall spawns after correct conditions

**Scenes and Flow**:
- [ ] BootScene loads all assets
- [ ] MenuScene buttons work
- [ ] Level 1, 2, 3 load correctly
- [ ] DeathScene shows after 0 lives
- [ ] LevelCompleteScene shows after finishing level
- [ ] Scene transitions are smooth

**Audio**:
- [ ] Background music plays in each scene
- [ ] Sound effects trigger at correct times
- [ ] No audio errors in console
- [ ] Music stops/starts appropriately between scenes

**Edge Cases**:
- [ ] Player doesn't fall through world bounds
- [ ] Stones don't spam (performance OK)
- [ ] Multiple zombies/stones don't cause lag
- [ ] Game doesn't crash on scene restart

### 3. Debug Tools
- Use Phaser's built-in physics debug: `arcade: { debug: true }`
- Add visual indicators for:
  - Player hitbox
  - Zombie hitbox
  - Stone hitbox
  - Collision areas

### 4. Performance Testing
- Monitor FPS (Phaser has built-in FPS display)
- Check memory usage (if many objects on screen)
- Test on different screen sizes (responsive)

### 5. Browser Compatibility
- Test in Chrome (primary)
- Test in Firefox (secondary)
- Ensure Web Audio API works

## Acceptance Criteria
- [ ] All items in test checklist pass
- [ ] No game-breaking bugs found
- [ ] Physics feel responsive and fair
- [ ] Game is fun to play!
- [ ] Performance is acceptable (60 FPS)

## Dependencies
- All other specs

## Created
2026-04-28
