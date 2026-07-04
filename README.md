<p align="center"><img src="assets/banner.svg" alt="Nerve Center" width="100%"></p>

# Nerve Center

A world-conquest strategy game prototype in Godot 4.

> **Status:** Phase 1A complete, parked. **Code:** opens if it ships. **This repo:** the public overview.

## What it is

A grand-strategy prototype: factions hold territory on a world map, turns resolve as simultaneous ticks, and faction AI plays the same rules the player does. Think slow-burn strategy where position and logistics beat clicking speed.

## How it works

<p align="center"><img src="assets/flow.svg" alt="Game loop" width="620"></p>

- **Tick engine**: all factions submit orders, then the world resolves one tick at a time. No turn-order advantage.
- **Faction AI**: plays by identical rules, no cheating bonuses.
- **World state**: territory, supply, and pressure modeled as data first, rendered second.

## Stack

Godot 4, GDScript.

## Why it's parked

Revenue ventures ship first. The prototype proved the core loop; it earns its development time back when the portfolio can afford a game studio arm. Parking a fun project on purpose is a feature of the portfolio, not a failure of the game.

---

Part of [BDP Industries](https://github.com/brocktherock52/ventures) &#183; Full story at [brockpivec.com](https://brockpivec.com)
