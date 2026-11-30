# 🌿 Whispering Grove: The Lost Forest

A cozy fantasy exploration & restoration adventure in a single HTML file. You are the new Guardian of a magical forest whose life energy has vanished — explore four regions, gather the forest's gifts, restore what is broken, befriend its spirits, and bring the grove back to life.

**▶ Play live:** https://mochiku444.github.io/whispering-grove/

No build step, no dependencies — just open `index.html` (or the live link) in any modern browser. Works on desktop and mobile.

## ✨ Features

- **One connected world** (~4800×3600) with four distinct regions: Whispering Woods, Crystal Falls, Golden Meadow, and Moonlight Lake — joined by gates that open as you level up.
- **Gathering:** seed pods, fallen logs, crystal clusters and dew sparkles with a channelled gather action, floating feedback, depletion and regrowth.
- **Restoration:** plant 16 mounds (6 flower types for the Garden Collection), revive 12 withered trees, relight 12 lanterns, and restore 4 great landmarks — the Heart Tree, Crystal Fountain, Sun Arch and Moon Shrine — each with visible transformations.
- **5 forest spirits** with drawn portraits, personalities, dialogue, quests and a 3-heart relationship system (quest rewards + flower gifting): Elder Mossback, Bramble, Ondine, Pip and Luna.
- **14 quests:** a 10-quest main story across 5 chapters, plus 4 spirit side quests (including Pip's hide-and-seek).
- **Progression:** Restoration Levels 1–6 unlock regions and charms — Dew Satchel, Swift Charm, Moon Lantern Charm, Grove Blessing — ending in the Grovekeeper finale at the Heart Tree, then free roam.
- **Synthesized audio:** wind, birdsong, proximity water, lake crickets and a full SFX set, all generated with Web Audio (no audio files), with positional panning, mute and volume controls.
- **Graphics presets** Low / Medium / High in the title-screen Settings — switchable any time without resetting your adventure.
- **Autosave** to localStorage every 10 seconds and on major events; Continue from the title screen.

## 🎮 Controls

| Action | Desktop | Mobile |
|---|---|---|
| Move | WASD / Arrow keys | Touch left half of screen — a floating joystick appears under your finger |
| Interact / talk / advance dialogue | E or Space | ✋ INTERACT button (or tap the dialogue) |
| Sprint | Hold Shift | — |
| Bag / Quests / Map | B / Q / M or HUD buttons | HUD buttons |
| Pause | Esc or P | ⏸️ HUD button |

## 🌷 How to play

1. Talk to Elder Mossback and follow the quest tracker (top-left).
2. Gather resources from glowing nodes, then spend them on mounds, trees, lanterns and landmarks.
3. Restoration XP levels you up: Lv 2 opens Crystal Falls, Lv 3 Golden Meadow, Lv 4 Moonlight Lake.
4. Harvest fully-grown flowers for Cut Flowers — gift them to spirits to raise their hearts.
5. Restore all four landmarks and reach Lv 6, then return to the Heart Tree for the finale.

## 🛠 Tech

Single self-contained `index.html` — Canvas 2D + vanilla JavaScript + Web Audio API. Zero external dependencies, zero assets; every sprite, sound and texture is drawn or synthesized in code.
