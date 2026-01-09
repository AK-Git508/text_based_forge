# Stonewalks Cross - Text-Based Adventure Game

A comprehensive text-based adventure game built in Python, featuring mining, crafting, combat, and exploration mechanics.

## Overview

Welcome to **Stonewalks Cross**, a new city where you begin your adventure as a young traveller. You'll learn the basics from Sensei Moro, gather resources through mining, craft weapons and armor, and battle zombies to gain experience and level up!

## Features

### 🗺️ Locations

- **Main Hub**: Return to the main menu to access all areas
- **Caves**: Mine rocks to collect various ores
- **Forge**: Craft weapons and armor from collected ores
- **Marketplace**: Sell your items to Marbles for gold
- **Pickaxe Shop**: Buy upgraded pickaxes from Maxacioussess
- **Portal**: Travel to other islands (requires level 10)

### ⛏️ Mining System

Mine rocks in the caves to collect ores. Your pickaxe determines your success rate and efficiency.

**Rock Types:**
- Pebble
- Rock
- Boulder

**Available Ores:**
| Ore | Rarity | From | Chance | Price |
|-----|--------|------|--------|-------|
| Stone | Common | Pebble | 1/1 | $3 |
| Sand Stone | Common | Pebble, Rock | 1/2 | $3.75 |
| Copper | Common | Pebble, Rock, Boulder | 1/3 | $4.50 |
| Iron | Common | Pebble, Rock, Boulder | 1/5 | $5.25 |
| Tin | Uncommon | Rock, Boulder | 1/7 | $6.38 |
| Silver | Uncommon | Rock, Boulder, Basalt Rock | 1/12 | $7.50 |
| Gold | Uncommon | Boulder, Basalt Rock | 1/16 | $19.50 |
| Mushroomite | Rare | Rock, Boulder | 1/22 | $12 |
| Platinum | Rare | Boulder, Basalt Rock | 1/28 | $12 |
| Bananite | Uncommon | Rock, Boulder | 1/30 | $12.75 |
| Cardboardite | Common | Rock, Boulder | 1/31 | $10.50 |
| Aite | Epic | Boulder | 1/44 | $16.50 |
| Poopite | Epic | Pebble, Rock, Boulder | 1/131 | $18 |

### ⛏️ Pickaxes

Upgrade your pickaxe to increase mining efficiency and luck.

| Pickaxe | Price | Mining Power | Luck | Rune Slots |
|---------|-------|--------------|------|------------|
| Stone Pickaxe | Free | 3 | 0% | 0 |
| Bronze Pickaxe | $150 | 7 | 0% | 0 |
| Iron Pickaxe | $500 | 10 | 5% | 0 |
| Gold Pickaxe | $1,500 | 16 | 15% | 1 |
| Platinum Pickaxe | $5,000 | 24 | 25% | 2 |
| Stonewake's Pickaxe | $3,333 | 33 | 10% | 3 |
| Arcane Pickaxe | $125,000 | 115 | 50% | 3 |

**Starting Equipment:** Bronze Pickaxe for $150 (purchased automatically)

### 🔨 Crafting System

#### Weapons

Forge weapons at the Forge using ores. Each weapon requires a specific number of ores (based on weapon size) and has a success rate.

**Daggers & Short Swords:**
- Dagger: 4.3 DMG, 0.35s, 6 ores, 1/1 success
- Falchion Knife: 4.3 DMG, 0.35s, 6 ores, 1/2 success
- Gladius Dagger: 4.3 DMG, 0.35s, 6 ores, 1/4 success
- Hook: 4.73 DMG, 0.39s, 6 ores, 1/16 success

**Swords:**
- Falchion Sword: 7.5 DMG, 0.59s, 8 ores, 1/1 success
- Gladius Sword: 7.875 DMG, 0.62s, 8 ores, 1/2 success
- Cutlass: 9.375 DMG, 0.66s, 8 ores, 1/2 success
- Rapier: 7.5 DMG, 0.49s, 8 ores, 1/4 success
- Chaos: 9.75 DMG, 0.59s, 8 ores, 1/16 success
- Candy Cane: 7.5 DMG, 0.44s, 8 ores, 1/8 success
- Hell Slayer: 10.125 DMG, 0.59s, 8 ores, 1/10 success

**Maces:**
- Mace: 6 DMG, 0.46s, 8 ores, 1/1 success
- Spiked Mace: 6.3 DMG, 0.46s, 8 ores, 1/2 success
- Winged Mace: 6.6 DMG, 0.46s, 8 ores, 1/4 success
- Hammerhead Mace: 6.9 DMG, 0.46s, 8 ores, 1/8 success
- Grave Maker: 7.8 DMG, 0.46s, 8 ores, 1/16 success

**Hand Weapons:**
- Ironhand: 7.6 DMG, 0.51s, 6 ores, 1/1 success
- Boxing Gloves: 8 DMG, 0.59s, 6 ores, 1/4 success
- Relevator: 9.6 DMG, 0.69s, 6 ores, 1/4 success
- Savage Claws: 8 DMG, 0.47s, 6 ores, 1/4 success

**Axes:**
- Axe: 7 DMG, 0.48s, 8 ores, 1/1 success
- Battleaxe: 7.35 DMG, 0.48s, 8 ores, 1/2 success
- Curved Handle Axe: 7.7 DMG, 0.48s, 8 ores, 1/4 success
- Spade Armed Axe: 8.05 DMG, 0.48s, 8 ores, 1/8 success

**Katanas:**
- Uchigatana: 8.5 DMG, 0.6s, 9 ores, 1/1 success
- Tachi: 8.925 DMG, 0.63s, 9 ores, 1/4 success

**Crusader Weapons:**
- Crusader Sword: 12 DMG, 1.0s, 9 ores, 1/1 success
- Long Sword: 12 DMG, 1.11s, 9 ores, 1/2 success

**Spears:**
- Spear: 7.5 DMG, 0.45s, 11 ores, 1/1 success
- Trident: 7.5 DMG, 0.45s, 11 ores, 1/2 success
- Angelic Spear: 9.75 DMG, 0.41s, 11 ores, 1/8 success

**Two-Handed Weapons:**
- Double Battle Axe: 15.75 DMG, 1.05s, 9 ores, 1/1 success
- Scythe: 14.25 DMG, 0.95s, 9 ores, 1/4 success
- Greater Battle Axe: 17.25 DMG, 1.0s, 9 ores, 1/4 success
- Wyvern Axe: 18.25 DMG, 0.91s, 9 ores, 1/4 success

**Great Weapons:**
- Great Sword: 20 DMG, 1.2s, 10 ores, 1/1 success
- Hammer: 22 DMG, 1.24s, 10 ores, 1/4 success
- Skull Crusher: 24 DMG, 1.4s, 10 ores, 1/8 success
- Dragon Slayer: 22 DMG, 1.2s, 10 ores, 1/16 success
- Comically Large Spoon: 18 DMG, 1.12s, 10 ores, 1/16 success
- Excalibur: 26 DMG, 1.12s, 10 ores, 1/1000 success (Legendary!)

#### Armor

Craft protective armor to increase your maximum HP.

**Light Armor:**
| Item | HP Boost | Ores | Success Rate |
|------|----------|------|--------------|
| Light Helmet | +3.75% | 3 | 1/1 |
| Light Leggings | +4.375% | 7 | 1/2 |
| Light Chestplate | +5% | 10 | 1/3 |

**Medium Armor:**
| Item | HP Boost | Ores | Success Rate |
|------|----------|------|--------------|
| Medium Helmet | +6.25% | 10-17 | 1/1 |
| Medium Chestplate | +8.75% | 17-30 | 1/3 |
| Medium Leggings | +7.5% | 17-27 | 1/2 |

**Knight Armor:**
| Item | HP Boost | Ores | Success Rate |
|------|----------|------|--------------|
| Knight Helmet | +12.5% | 20-35 | 1/1 |
| Knight Chestplate | +16.25% | 27-46 | 1/3 |
| Knight Leggings | +13.75% | 30-46 | 1/2 |

### ⚔️ Combat System

Encounter enemies while mining! Combat features three actions:

**Actions:**
1. **Attack** - Deal damage to the enemy
2. **Defend** - Reduce incoming damage
3. **Run** - Attempt to escape (50% chance)

**Enemies:**

| Enemy | Health | Damage | Level | Gold | Experience |
|-------|--------|--------|-------|------|------------|
| Zombie | 20-52 | 6-11.2 | 1-5 | 5-10 | 10-20 |
| Elite Zombie | 70-295 | 20 | 1-10 | 5-10 | 10-20 |
| Delver Zombie | 40-175 | 12-30.4 | 1-10 | 10-20 | 20-40 |
| Brute Zombie | 220-370 | 28-47.5 | 5-10 | 32.5-45 | 43-60 |

**Loot:** Defeating enemies grants gold and experience points.

### 🏪 Marketplace

Sell your ores, weapons, and armor to Marbles for gold. Choose to sell individual items or your entire inventory.

### 👥 NPCs

**Sensei Moro:** Your mentor who introduces you to the game. Talk to him anytime to check your level.

**Maxacioussess:** The Pickaxe Shop owner. Purchase upgraded pickaxes to improve mining efficiency.

**Marbles:** The Marketplace vendor. Buy and sell items here.

## Progression System

### Level & Experience

- **Starting Level:** 0
- **Starting HP:** 100
- **Level Up:** Requires 100 experience points
- **Rewards:** +10 max HP per level
- **Level 10 Requirement:** Needed to use the Portal

### Portal Travel

- **Requirement:** Level 10
- **Status:** Island 2 is currently under construction
- **Future:** More islands coming soon!

## Getting Started

### Initial Setup
1. Game automatically provides 1000 gold coins
2. Portal acquired (free)
3. Bronze Pickaxe purchased for 150 gold (total: 850 gold remaining)

### First Steps
1. Mine rocks in the Caves to gather ores
2. Sell ores at the Marketplace to earn more gold
3. Upgrade your pickaxe at the Pickaxe Shop
4. Craft weapons and armor at the Forge
5. Fight enemies to gain experience and level up
6. Reach level 10 to unlock the Portal

## Game Mechanics

### Mining Luck
- Your pickaxe's luck stat increases ore rarity chances
- Each 1% luck increases your chances of finding rare ores
- Higher mining power doesn't affect ore type, only success rates

### Ore Acquisition
- Ores are obtained from rocks while mining
- The ore found depends on the rock type and random chance
- Luck stat from your pickaxe increases rare ore chances

### Forging
- Use collected ores to craft weapons and armor
- Each item has a base success rate
- Failed forges consume your ores
- Successful forges add items to your inventory

### Combat
- Random 20% chance to encounter a zombie while mining
- Combat is turn-based with three action choices
- Defending reduces damage by 50-80%
- Running has a 50% success rate
- Defeating enemies grants gold and experience

## Running the Game

```bash
python main.py
```

**Requirements:** Python 3.6+

## Controls

- Use number keys to navigate menus
- Type quantities when needed
- Confirm actions with 'y' or 'n' when prompted

## Tips for Success

1. **Early Game:** Focus on mining and selling ores to build up gold
2. **Mid Game:** Upgrade your pickaxe to find rarer ores more frequently
3. **Mid Game:** Start crafting basic weapons and armor
4. **Late Game:** Focus on crafting legendary weapons like Excalibur
5. **Combat:** Use Defend strategy against high-damage enemies
6. **Leveling:** Mine frequently to increase chances of combat encounters

## Future Features

- Island 2: Under construction
- More enemy types
- Unique weapon effects
- Boss battles
- Trading system with other players
- Inventory upgrades
- Special abilities based on equipment

## Version

**Current Version:** 1.0
**Release Date:** January 2026

## Developers

- Mudhassir Khan
- Aariz Khan
- GitHub Copilot

## License

This game is created for educational purposes.

---

**Enjoy your adventure in Stonewalks Cross!**
