# Ant Farm 3D

A living ant colony in a glass terrarium. It starts with one queen. She digs her nest in real time in 3D soil, lays eggs, and workers hatch and help.

**Play:** https://buffyai.github.io/ant-farm/

## What happens

- **The queen digs first.** She cuts a shaft down, a chamber, a deeper room and a side branch, one soil voxel at a time.
- **Eggs and workers.** Once the nest is dug she lays eggs. Each egg hatches into a worker ant.
- **Workers work.** They carry food down to the queen, dig new tunnels, and haul each grain of soil out to a mound on the sand.
- **Feed them.** Pick a food (Crumb, Sugar, Leaf, Apple, Seed) and tap the sand.
- **Time speed.** 1x, 2x, 4x, 8x or 16x.
- **Look around.** Drag to orbit the tank. Scroll to zoom.

## How it works

- The soil is 20 x 14 x 8 voxels in one instanced mesh. A dug voxel is removed, so tunnels are real 3D holes with visible walls.
- Ants walk on a graph of dug cells plus the sand surface (breadth-first search routing).
- Ant models are built from instanced body parts (gaster, thorax, head, mandibles, antennae, six legs with a walking gait, gold crown for the queen).
- Built with three.js r160 from a CDN. One file, no build step.

## Files

- `index.html` — the whole game.
- `README.md` — this file.
