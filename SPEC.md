# 斗地主 (Fight the Landlord) - HTML Card Game

## Concept & Vision

A luxurious, retro-Chinese themed Fight the Landlord (斗地主) card game that evokes the atmosphere of high-stakes gambling parlors in 1920s Shanghai. Rich crimson and gold palette, art-deco geometric patterns, and fluid card animations create an unforgettable experience. The game feels both timeless and premium.

## Design Language

### Aesthetic Direction
**"Golden Age Shanghai Casino"** - Art deco meets traditional Chinese gambling. Geometric gold borders, deep crimson backgrounds, jade green accents, and paper lantern-inspired ambient lighting effects.

### Color Palette
```css
--color-bg-deep: #1a0a0a;        /* Deep burgundy-black */
--color-bg-table: #2d1810;        /* Mahogany felt */
--color-primary: #c41e3a;          /* Chinese red */
--color-gold: #d4af37;            /* Antique gold */
--color-gold-light: #f4d03f;      /* Bright gold accent */
--color-jade: #00a86b;            /* Jade green for farmers */
--color-text: #f5e6d3;            /* Warm cream */
--color-card-back: #8b0000;       /* Dark red for card backs */
--color-white: #ffffff;
```

### Typography
- **Display/Logo**: "Cinzel Decorative" (art deco feel) with Chinese "斗地主" fallback
- **UI/Scores**: "Noto Serif SC" for Chinese characters, "Playfair Display" for numbers
- **Card Values**: "Libre Baskerville" - elegant serif for card faces

### Motion Philosophy
- **Card dealing**: Staggered cascade from deck, 80ms delay between cards, ease-out-back curve
- **Card plays**: Cards float up, hover in place, then swoosh to center (400ms)
- **Card collection**: Winner's cards sweep toward them, loser's cards fade
- **Ambient**: Subtle floating particles (gold dust), gentle table lamp glow pulse
- **Interactions**: Cards lift and glow on hover, satisfying click feedback

### Visual Assets
- Custom SVG playing cards with art-deco styling
- Geometric border patterns (SVG)
- Gold foil texture overlay on key elements
- Decorative Chinese cloud patterns

## Layout & Structure

### Main Game Screen
```
┌─────────────────────────────────────────────────────┐
│  [Logo/Title]              [Score: 0]  [Bet: 100]  │
├─────────────────────────────────────────────────────┤
│                                                     │
│              ┌───┐  PLAYER 2 (AI)                  │
│              │ 3 │  └───cards──┘                   │
│              └───┘                                  │
│                                                     │
│   ┌───┐                           ┌───┐             │
│   │ 2 │  PLAYER 1 (AI)           │ 1 │  PLAYER 3 (AI)
│   │   │  └───cards──┘            │   │  └───cards──┘
│   └───┘                           └───┘             │
│                                                     │
│              ══ CENTER PLAY AREA ══                 │
│              [Last play: 3-3-3]                    │
│                                                     │
├─────────────────────────────────────────────────────┤
│         ┌─────────────────────────┐                 │
│         │    YOUR CARDS (17)      │                 │
│         │  ┌──┐┌──┐┌──┐┌──┐┌──┐  │                 │
│         │  │♠ ││♥ ││♦ ││♣ ││王 │  │                 │
│         │  └──┘└──┘└──┘└──┘└──┘  │                 │
│         └─────────────────────────┘                 │
│         [出牌]  [不出]  [提示]                      │
└─────────────────────────────────────────────────────┘
```

### Responsive Strategy
- Desktop-first design (1200px+)
- Tablet: Stack player areas more compactly
- Mobile: Simplified layout, larger touch targets

## Features & Interactions

### Core Game Flow
1. **Start Screen**: Animated logo reveal, "开始游戏" button with gold glow
2. **Deal Animation**: Cards cascade from center deck to each player (staggered)
3. **Landlord Selection**: 3 extra cards appear center, landlord revealed with fanfare
4. **Main Gameplay**: Turn-based card plays with AI
5. **Round End**: Winner announcement, score updates, "再来一局" button

### Card Playing Mechanics
- **Select**: Click card to select (lifts up 20px + glow)
- **Play**: Click selected cards to play, or use action buttons
- **Invalid Play**: Cards shake, brief red flash, auto-deselect after 1s
- **Pass**: "不出" button available when player can pass

### AI Behavior
- Smart card selection based on hand analysis
- Various difficulty nuances (occasionally "mistakes" for fun)
- Chat-bubble style thinking indicators: "在想..." before play

### Scoring
- Landlord wins: Farmers lose bet amount, Landlord gains 2x
- Farmer wins: Landlord loses bet × 2, Farmers gain bet
- "炸弹" (Bomb): Multiplies pot

## Component Inventory

### Playing Card
- **Default**: Card face with art-deco border, subtle shadow
- **Hover**: Lift 8px, gold glow around edge
- **Selected**: Lift 20px, bright gold border, pulse animation
- **Playing**: Float to center, scale up 1.1x, then resolve
- **Disabled**: Grayscale, 50% opacity

### Player Panel
- **Avatar**: Circular with gold border, player icon (👤/🤖)
- **Status Badge**: "地主" (Landlord) in red, "农民" (Farmer) in green
- **Card Count**: Number badge with geometric frame
- **Thinking State**: Animated "..." or "在想..."

### Action Buttons
- **出牌 (Play)**: Gold gradient, jade hover, disabled when invalid
- **不出 (Pass)**: Subtle, darkens on hover
- **提示 (Hint)**: Info icon, reveals best play with highlight

### Score Display
- Ornate frame with geometric corners
- Animated number roll on change
- Gold numerals, Chinese character labels

### Center Play Area
- Recessed felt area with decorative border
- Shows last played cards with owner indicator
- "等待出牌..." when current player's turn

### Landlord Cards (3 Extra)
- Face-down cards with special gold backs
- Reveal animation: flip with golden sparkle
- After reveal: small badges showing values

## Technical Approach

### Stack
- Single HTML file with embedded CSS and JavaScript
- Vanilla JS with ES6+ features
- CSS Grid + Flexbox for layout
- CSS Custom Properties for theming
- CSS Animations + JS for complex sequences

### Architecture
```
Game State Machine:
  IDLE → DEALING → LANDLORD_REVEAL → PLAYING → ROUND_END

Classes:
  - Card: suit, rank, element, state
  - Player: cards[], role, isAI, score
  - Game: state, players[], currentPlayer, lastPlay, deck
```

### Card Representation
- Suits: ♠ ♥ ♦ ♣ (indexes 0-3)
- Ranks: 3-10, J, Q, K, A, 2 (indexes 0-12), 小王(14), 大王(15)
- Special combos: 炸弹(4-of-a-kind+), 顺子, 连对, 飞机

### AI Logic
```
1. Analyze hand for valid plays
2. Score each play by strategic value
3. Prefer: follow-suit, use high cards, save bombs
4. Add randomness for human-like mistakes
```
