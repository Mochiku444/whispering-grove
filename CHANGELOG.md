# Changelog — Whispering Grove: The Lost Forest

## v1.0.0 — 2026-11-30

Initial release.

- Complete cozy restoration adventure in one self-contained `index.html` (Canvas 2D, vanilla JS, zero dependencies).
- Connected 4800×3600 world with 4 regions (Whispering Woods, Crystal Falls, Golden Meadow, Moonlight Lake) joined by level-gated chokepoints (fallen-stone bridge, hedge gates, stone arch).
- Gathering system: seed pods, logs, crystal clusters, dew sparkles — 0.8s channel, yields, depletion and timed regrowth; hidden Moonlight Lake sparkles revealed by the Moon Lantern Charm.
- Restoration: 16 planting mounds with 3 growth stages and a 6-flower Garden Collection, 12 withered trees, 12 lanterns, 4 multi-resource landmarks with progress rings and chapter celebrations.
- 5 spirits with drawn portraits, typewriter dialogue, choices, 3-heart relationships, quest rewards and flower gifting (60s per-spirit cooldown).
- 14 quests: 10-quest main chain across 5 story chapters + 4 spirit side quests; HUD quest tracker and quest panel.
- Restoration Levels 1–6 with unlocks: Crystal Falls + Dew Satchel (L2), Golden Meadow + Swift Charm (L3), Moonlight Lake + Moon Lantern Charm (L4), Grove Blessing (L5), Grovekeeper finale (L6) with a light-bloom wave and completion stats screen, then free roam.
- Dynamic Floating Joystick on the left half of the screen (spawns at touch point, pointer-tracked, multitouch-safe with the INTERACT button), keyboard + sprint, ≥44px touch targets, safe-area aware layout.
- Graphics presets Low/Medium/High in title Settings only (pixelRatio caps 1/1.5/2, shadows/glow/particle scaling), switchable without resetting progress; pause menu carries Resume/Sound/How to Play/Quit only.
- Fully synthesized Web Audio: wind, birds, proximity water, lake crickets; positional StereoPanner SFX; mute + volume in Settings, quick-mute in HUD.
- localStorage autosave (`whispering_grove_save_v1`) every 10s and on major events; Continue / New Game (with overwrite confirm) on the title screen.
- Pre-release QA (Playwright + Chromium, 26 automated checks, all passing): fixed small-screen HUD overflow (top bar now wraps on ≤600px widths) and kept bridges/gate mouths clear of scattered decor so chokepoints can never be blocked.
