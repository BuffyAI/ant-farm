# Ant Farm

A cute 3D ant colony in a glass tank. Drop food on the sand and watch the ants carry it down into their tunnels to the queen.

**Play:** https://buffyai.github.io/ant-farm/

## How to play

1. Pick a food type at the bottom: Crumb, Sugar, Leaf, Apple or Seed.
2. Tap (or click) the sand to drop it. Ants run up through the entrance tunnel and carry it down to the pantry by the queen.
3. Every 3 foods stored hatches a new ant.
4. Drag on the tank to look around from the side.

## What is inside

- A glass tank with a soil cross-section and a carved tunnel network. The ants walk along the real tunnel graph (10 rooms, depth-first search routing).
- A queen with a golden crown, eggs, and a food pile that grows as you feed the colony.
- Simple ant AI: wander between rooms, fetch food, carry it home, then wait.
- Built with three.js r160 from a CDN. One file, no build step.

## Files

- `index.html` — the whole game.
- `README.md` — this file.

## Updates (v2)

- The terrarium now has dirt, four plants, grass tufts, stones and grass along the sand.
- The sand top is made of **520 individual grains**. Ants dig loose grains from a dig area on the left, carry them one at a time and pile them on a mound on the right. The dark pit under the dig area grows as they dig.
- `Dig!` button sends two more ants to dig. Ants also dig on their own.
- HUD shows Food, Grains dug and Ants.
