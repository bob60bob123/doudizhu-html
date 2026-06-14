# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-file HTML 斗地主 (Fight the Landlord) card game with:

- Art deco Shanghai casino theme (gold/crimson palette)
- Complete game logic: bidding, playing, scoring
- AI opponents with strategic decision-making (card counting, team cooperation)
- Sound effects and Chinese voice announcements via Web Audio API and SpeechSynthesis
- Card type validation for all 斗地主 combinations

## Commands

### Testing

- Open `doudizhu-game.html` in a browser to test
- Use Chrome DevTools MCP for automated testing: `mcp__chrome-devtools__navigate_page`, `mcp__chrome-devtools__click`, etc.
- Reload page: `mcp__chrome-devtools__navigate_page({type: "reload"})`

### Validation (Windows)

```bash
# Extract and check JS syntax
node -e "const fs=require('fs'); const html=fs.readFileSync('doudizhu-game.html','utf8'); const m=html.match(/<script>([\s\S]*?)<\/script>/); if(m){fs.writeFileSync('temp_game.js',m[1]);}else{console.log('No script found')}}"
node --check temp_game.js
rm temp_game.js
```

## Architecture

### Single File Structure

- **CSS** (lines ~10-850): Art deco styling, card designs, animations, layout
- **HTML** (lines ~850-960): Game UI markup, action buttons
- **JavaScript** (lines ~960-2700): Game classes, logic, AI

### Key Classes

- `Card`: suit, rank, value, id, createCardElement()
- `Player`: cards[], role ('landlord'|'farmer'), removeCards()
- `Game`: state machine, players[], currentPlayerIndex, lastPlay, deck, sound/audio, card counting

### Game State Machine

```
IDLE → DEALING → BIDDING → PLAYING → ROUND_END
```

### Card Types (CARD_TYPES enum)

- SINGLE, PAIR, TRIPLE
- TRIPLE_SINGLE, TRIPLE_PAIR
- STRAIGHT (5+ consecutive), STRAIGHT_PAIR (3+ consecutive pairs)
- PLANE, PLANE_SINGLE, PLANE_PAIR
- BOMB (4-of-a-kind), ROCKET (王炸)

### Card Value System

- Ranks 3-10, J, Q, K, A = values 3-14
- 2 = value 15
- 小王 = 16, 大王 = 17

### Bidding System

- 3 players take turns bidding (抢地主/不抢)
- `currentBid`, `currentBidder` track highest bidder
- Landlord gets 3 extra cards and plays first

### Scoring / Betting System

- `baseBet = 100` (底注)
- `currentBet = baseBet × landlord bid score` (本局压住)
- `bidMultiplier` doubles with each bomb/rocket played
- Example: Call 3分 → base bet 300; play a bomb → 600

### Pass Logic (Critical)

- When 2 consecutive passes occur after a play, `lastPlay` is cleared
- Play returns to the player who was challenged (`challengedPlayer = this.lastPlayPlayer`)
- This allows the challenged player to lead a new play

### AI Strategy

- **Card counting**: `initRemainingCards()`, `isValueDead()`, `getRemainingCount()` track played cards
- **First play** (`getSmartFirstPlay`): Low pairs/singles first, save strong cards; leads straights/pairs sequences when backing cards available
- **Beat detection** (`getValidPlays`): Find all valid plays that beat last play
- **Play selection** (`selectBestPlay`): Scores plays based on card strength, dead cards, bet size, game phase
- **Bomb/Rocket usage** (`shouldUseBomb`, `shouldUseRocket`): Strategic timing based on hand size and bet level
- **Team cooperation** (`shouldPassToSaveCards`): Farmers pass to save bombs when teammate is playing big cards

## Guidelines

### Bug Fix Pattern

When fixing pass/turn bugs, check:

1. `makePass()` - does it correctly track `passCount` and `lastPlay` clearing?
2. `nextPlayer()` - does it cycle correctly through 3 players?
3. After clearing `lastPlay`, does `currentPlayerIndex` go to the right player?

### Card Validation

- `analyzePlay()` identifies card type from selected cards
- `isValidPlay()` checks if a play can beat the last play
- Both must handle all CARD_TYPES correctly

### Sound System

- `playTone()`, `playNoise()` for card shuffle/deal sounds
- `playCardSound()` for card plays, `playBombSound()`, `playRocketSound()`
- `speak()` via SpeechSynthesis for Chinese announcements
- `soundEnabled` flag controls all audio

### Adding New Card Types

When adding new CARD_TYPES:

1. Add to `CARD_TYPES` enum
2. Handle in `analyzePlay()` to detect the pattern
3. Handle in `isValidPlay()` to check if it can beat last play
4. Handle in `getValidPlays()` to generate valid follow-up plays
5. Handle in `announceCardType()` for voice announcement
6. Update `getKeyValue()` for comparison
