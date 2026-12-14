# Example 5 — Game Production: Ship a small mobile puzzle game v1.0

## Initialization (interview)

User:

> I want to make and release a small mobile puzzle game.

You:

> 1. Which platforms? A) Android only B) iOS only C) both
> 2. What scope? A) 10 levels, one mechanic B) 30 levels, one mechanic + one twist C) 60 levels, multiple mechanics
> 3. Monetization? A) free with ads B) free with one IAP unlock C) paid upfront
> 4. Do you have art and sound assets? A) yes, ready B) placeholder art, need to source some C) need full art and sound direction
> 5. What timeline? A) 4 weeks B) 8 weeks C) 12 weeks
> 6. What engine/team? A) Unity, just me + AI B) Godot, just me + AI C) Unreal, small team

User:

> 1. C
> 2. B
> 3. B
> 4. B
> 5. B
> 6. A

## 1. Determine — the end goal

> 1. Release v1.0 of a 30-level mobile puzzle game with one core mechanic plus one twist and one IAP unlock on iOS and Android, built in Unity using placeholder art supplemented by sourced assets, within 8 weeks.

## 2. Split + 3. Visualize — level 1

> 1. Release v1.0 of a 30-level mobile puzzle game (one core mechanic + one twist, one IAP unlock) on iOS and Android, built in Unity with placeholder + sourced assets, within 8 weeks.
> 1.1 Design the game
> 1.2 Build the game
> 1.3 Test and polish
> 1.4 Publish

## 3. Visualize — level 2

> ...
> 1.1 Design the game
> 1.1.1 Define the core loop and progression
> 1.1.2 Specify levels and economy
> 1.1.3 Define art and sound direction and source assets
> 1.2 Build the game
> 1.2.1 Set up Unity project and core systems
> 1.2.2 Implement gameplay and UI
> 1.2.3 Implement levels and progression
> 1.2.4 Add monetization and analytics
> 1.3 Test and polish
> 1.3.1 Internal testing on devices
> 1.3.2 Closed beta
> 1.4 Publish
> 1.4.1 Store assets and listings
> 1.4.2 Submit and release

## 3. Visualize — level 3

> ...
> 1.1.1 Define the core loop and progression
> 1.1.1.1 Write a one-page design doc: loop, win/fail, progression
> 1.1.1.2 Define the difficulty curve across 30 levels
> 1.1.2 Specify levels and economy
> 1.1.2.1 Design level maps and the order mechanics are introduced
> 1.1.2.2 Set coin rewards, hint costs, and the one IAP unlock
> 1.1.3 Define art and sound direction and source assets
> 1.1.3.1 Define the art style and UI mockups
> 1.1.3.2 List the sprites, SFX, and music needed and source them
> 1.2.1 Set up Unity project and core systems
> 1.2.1.1 Create the project, scenes, and iOS/Android build targets
> 1.2.1.2 Implement save system, audio manager, and scene flow
> 1.2.2 Implement gameplay and UI
> 1.2.2.1 Implement the puzzle core mechanic and input
> 1.2.2.2 Implement HUD, menus, settings, and level select
> 1.2.3 Implement levels and progression
> 1.2.3.1 Build the level data system and the first 10 levels
> 1.2.3.2 Build the remaining 20 levels and the unlock flow
> 1.2.4 Add monetization and analytics
> 1.2.4.1 Implement the one IAP unlock via the store SDK
> 1.2.4.2 Add analytics events for level start, completion, and IAP
> 1.3.1 Internal testing on devices
> 1.3.1.1 Build and test on 2 Android and 2 iOS devices
> 1.3.1.2 Log and fix the top 10 bugs
> 1.3.2 Closed beta
> 1.3.2.1 Recruit 10 testers and distribute builds
> 1.3.2.2 Collect feedback, fix issues, and tune difficulty
> 1.4.1 Store assets and listings
> 1.4.1.1 Prepare icons, screenshots, and descriptions for both stores
> 1.4.1.2 Create store accounts, records, and privacy/data forms
> 1.4.2 Submit and release
> 1.4.2.1 Submit builds to App Store and Google Play
> 1.4.2.2 Resolve review feedback and release v1.0

## 4. Visualize — level 4

> ...
> 1.1.1.1 Write a one-page design doc: loop, win/fail, progression — one page, explicit win/fail conditions
> 1.1.1.2 Define the difficulty curve across 30 levels — easy (1–10), medium (11–20), hard (21–30)
> 1.1.2.1 Design level maps and the order mechanics are introduced — core mechanic first 5, twist at level 6
> 1.1.2.2 Set coin rewards, hint costs, and the one IAP unlock — reward formula, hint price, IAP price
> 1.1.3.1 Define the art style and UI mockups — color palette, icon style, 4 core screens
> 1.1.3.2 List the sprites, SFX, and music needed and source them — asset list with license/free sources
> 1.2.1.1 Create the project, scenes, and iOS/Android build targets — Unity project, 3 scenes, both targets
> 1.2.1.2 Implement save system, audio manager, and scene flow — JSON save, volume/SFX, scene transitions
> 1.2.2.1 Implement the puzzle core mechanic and input — swap/merge/move rule with touch input
> 1.2.2.2 Implement HUD, menus, settings, and level select — score, moves, pause, restart, level map
> 1.2.3.1 Build the level data system and the first 10 levels — ScriptableObject/JSON level definitions
> 1.2.3.2 Build the remaining 20 levels and the unlock flow — 20 levels plus sequential unlock and saved progress
> 1.2.4.1 Implement the one IAP unlock via the store SDK — Unity IAP product, purchase flow, restore
> 1.2.4.2 Add analytics events for level start, completion, and IAP — event names, params, test dashboard
> 1.3.1.1 Build and test on 2 Android and 2 iOS devices — install builds, run full level sweep
> 1.3.1.2 Log and fix the top 10 bugs — bug list with repro, prioritize, fix and retest
> 1.3.2.1 Recruit 10 testers and distribute builds — TestFlight/internal track invites
> 1.3.2.2 Collect feedback, fix issues, and tune difficulty — survey, top 5 fixes, level difficulty tweaks
> 1.4.1.1 Prepare icons, screenshots, and descriptions for both stores — 1 icon, 5 screenshots, 2 descriptions
> 1.4.1.2 Create store accounts, records, and privacy/data forms — developer accounts, app records, data safety
> 1.4.2.1 Submit builds to App Store and Google Play — production build uploads and metadata
> 1.4.2.2 Resolve review feedback and release v1.0 — answer reviewer notes, approve, publish

## 5. Repeat — smallest units

Level 4 is the smallest unit for every branch.

## 6. Execution plan

> Step 1 (parallel): 1.1.1.1, 1.1.3.1
> Step 2 (parallel): 1.1.1.2, 1.1.2.1, 1.1.3.2
> Step 3 (parallel): 1.1.2.2, 1.2.1.1
> Step 4: 1.2.1.2
> Step 5 (parallel): 1.2.2.1, 1.2.3.1
> Step 6 (parallel): 1.2.2.2, 1.2.3.2
> Step 7 (parallel): 1.2.4.1, 1.2.4.2
> Step 8: 1.3.1.1
> Step 9: 1.3.1.2
> Step 10 (parallel): 1.3.2.1, 1.4.1.2
> Step 11 (parallel): 1.3.2.2, 1.4.1.1
> Step 12: 1.4.2.1
> Step 13: 1.4.2.2
