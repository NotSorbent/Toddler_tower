# Toddler_tower

## Project Overview
A browser-based block-stacking game inspired by toddlers' irresistible urge to knock things over.
Players stack blocks to reach a target height, then experiment with toddler characters knocking
the tower down. Built as a fun, colourful game for young children.

## Tech Stack
- HTML5 / CSS3 / JavaScript (vanilla, no build tools)
- [Matter.js](https://brm.io/matter-js/) — 2D physics engine loaded via CDN
  - Handles gravity, collisions, and block-toppling naturally

## Project Structure
```
Toddler_tower/
├── CLAUDE.md       ← project instructions for Claude
├── README.md       ← human-readable project info
├── index.html      ← game entry point; loads Matter.js and game.js
├── style.css       ← full-screen canvas styling
└── game.js         ← all game logic
```

## Current Goals
- Build an initial playable prototype:
  - Render a canvas with a physics world
  - Allow the player to stack blocks
  - Introduce a toddler character that can knock the tower down

## Rules & Constraints
- Target audience is toddlers — keep UI **bold, colourful, and extremely simple**
- No build tools (webpack, Vite, etc.) — plain HTML/CSS/JS only
- Load external libraries via CDN `<script>` tags only
- Prefer readable, well-commented code over clever abstractions

## Status
- [x] Project initialized
- [x] README created
- [ ] Render canvas with Matter.js physics world
- [ ] Block-stacking mechanic
- [ ] Toddler knock-down mechanic
