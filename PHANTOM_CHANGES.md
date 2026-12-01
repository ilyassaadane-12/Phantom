# Phantom for Minecraft 1.21.11

A modified version of LiquidBounce (https://github.com/CCBlueX/LiquidBounce),
Copyright (c) CCBlueX, licensed under GPL-3.0 (see LICENSE).
Based on release v0.37.0, commit e77a6699123fad2e2d50748c0c7f764932bb0b13.

## Changes (2026-12-01)
- Renamed visible branding to Phantom and replaced the logo with a text wordmark.
- The mod id, resource namespace and Java packages remain `liquidbounce`.
- Settings are stored in the `Phantom` folder.
- DamageParticles: entity cleanup uses an ID lookup instead of a linear search.
- ArrayList HUD: coalesced refresh requests and removed a leaked subscription.
- Taco HUD: the timer is cleared when the element is removed.

## Build (needs internet, JDK 21 and Node.js)
    ./gradlew build
The jar is written to `build/libs/`. Not compiled or tested in game.
