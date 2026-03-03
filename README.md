# Micro-Manager: Immune Response

A browser-based survival shooter game where you play as the immune system's last line of defense. Fight against viral pathogens across different organs in the human body.

## Overview

**Micro-Manager** is an action-packed HTML5 canvas game where you control a white blood cell (antibody) to defend the body against waves of hostile pathogens. Navigate through three distinct biological environments - the Bloodstream, Lungs, and Heart - each with unique hazards and challenging bosses.

## How to Play

### Controls

| Key | Action |
|-----|--------|
| **WASD / Arrow Keys** | Move the antibody |
| **Mouse** | Aim direction |
| **Auto-fire** | Shoots antibodies automatically toward mouse cursor |
| **SPACE** | Dash ( grants temporary invincibility) |
| **SHIFT / Right Click** | Activate shield (consumes energy) |
| **ENTER** | Start game / Restart after game over |
| **1, 2, 3** | Select upgrades during upgrade screen |

### Gameplay Mechanics

- **Health (HP)**: Your antibody's health. Game over when it reaches zero.
- **Energy**: Used for dashing and shielding. Regenerates over time.
- **DNA**: Collected from defeated enemies. Used to purchase upgrades between waves.

## Game Features

### Player Upgrades

#### Offensive Upgrades
- **Triple Shot**  - Fire 3 antibodies in a spread pattern
- **Rapid Fire**  - Fire rate increased by 60%
- **Piercing Antibodies**  - Antibodies penetrate through enemies
- **Explosive Antibodies**  - Antibodies detonate on impact
- **Chain Lightning**  - Kill shots arc to nearby enemies

#### Defensive Upgrades
- **Membrane Boost**  - Max health +40, heal immediately
- **Quick Recovery**  - Regeneration rate tripled
- **Energy Cells**  - Max immune energy +50
- **Reflex Boost**  - Dash cooldown reduced by 40%

#### Mutation Upgrades
- **Glass Cannon**  - Damage ×2.2, but max HP −40
- **Viral Absorption**  - Gain 6 HP per kill
- **Poison Trail**  - Leave a damaging toxin trail
- **Overclock Mode**  - +25% all stats, drains energy over time

### Enemy Types

1. **Basic Pathogens** - Standard enemies with simple shooting patterns
2. **Mutated Strains** - Faster, spiral bullet patterns, sometimes armored
3. **Adaptive Strains** - Evolve during battle, can spawn minions and use homing shots

### Organs / Levels

#### 1. Bloodstream (Tutorial)
- **Background**: Dark red (#070003)
- **Boss**: Hemovirus Prime (700 HP)
- **Hazards**: None (tutorial level)
- **Difficulty**: Easy

#### 2. Lungs (Respiratory Zone)
- **Background**: Deep blue (#000810)
- **Boss**: Pulmonax Omega (1000 HP)
- **Hazards**: Wind currents affect movement and bullets
- **Difficulty**: Medium

#### 3. Heart (Final Zone)
- **Background**: Dark crimson (#0b0002)
- **Boss**: Cardio-Ω Strain (1400 HP)
- **Hazards**: Heartbeat walls, pulsing environment
- **Difficulty**: Hard

### Boss Mechanics

Bosses have two phases:
- **Phase 1**: Standard attack patterns
- **Phase 2 (50% HP)**: Enraged mode with increased fire rate and new attack patterns

### Viral Adaptation System

The game tracks your playing style and enemies will adapt:
- **Homing Shots** - If you dash frequently (>10 times)
- **Shield Pierce** - If you rely heavily on shielding (>350 frames)
- **Armored Enemies** - If you deal high damage (>60 damage rate)
- **Minion Spawn** - If you kill many enemies (>25 kills)

## Technical Details

### Technology Stack
- Pure HTML5 Canvas
- Vanilla JavaScript (no external dependencies)
- CSS3 for styling

### File Structure
```
micro-manager/
├── micro-manager.html    # Complete game (single file)
└── README.md            # This file
```

### Browser Compatibility
- Works in all modern web browsers
- Recommended: Chrome, Firefox, Edge

## Running the Game

Simply open the `micro-manager.html` file in any modern web browser:

```
bash
# On Windows
start micro-manager.html

# On macOS
open micro-manager.html

# On Linux
xdg-open micro-manager.html
```

Or drag and drop the file into your browser window.

## Game Tips

1. **Master the Dash**: Use dash strategically to dodge bullet patterns and reposition quickly.

2. **Shield Management**: Shield is powerful but drains energy. Balance offense with defense.

3. **Adaptation Awareness**: The virus adapts to your playstyle. If you notice enemies changing tactics, switch your approach!

4. **Upgrade Synergies**: Some upgrades work great together:
   - Chain Lightning + Explosive Antibodies = Area denial
   - Rapid Fire + Glass Cannon = Maximum damage output
   - Viral Absorption + Quick Recovery = Sustain build

5. **Boss Strategy**:
   - Learn attack patterns in Phase 1
   - Phase 2 is harder - stay mobile
   - Prioritize dodging over shooting during bullet hells
