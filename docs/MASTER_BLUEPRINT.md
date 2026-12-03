# LIVORA — Master Development Blueprint

## Product identity
- **Name:** LIVORA
- **Tagline:** Your World. Your Life. Your Story.
- **Genre:** Original 3D open-world life simulation
- **Initial development target:** Browser-based 3D prototype; evaluate a full game engine and mobile builds after the playable slice is proven.
- **Creative direction:** A believable world with distinct cities, environments, social freedom, and player-created stories.

## LIVORA WORLD — long-term world map
The long-term world concept contains five major regions/cities. The visual references below are inspiration only; all maps, architecture, names, and assets must be original.

1. **ANTEN** — inspired by Athens and the Mediterranean: historic neighbourhoods, Greek-inspired homes, coastal roads, cafés, plazas, and modern districts.
2. **ISTANORA** — inspired by Istanbul: two large urban sides divided by a sea strait and connected by a signature bridge. The bridge and waterfront skyline should be original designs, not copies of real landmarks.
3. **VANTARA CITY + GRAND ISLAND** — the skyscraper side is officially named **VANTARA CITY**, with dense high-rise towers, business districts, luxury hotels, and penthouses. Across a wide blue-water channel is **GRAND ISLAND**, an exclusive luxury residential area with private villas, mansions, landscaped gardens, and pools. A signature bridge connects VANTARA CITY to GRAND ISLAND.
4. **ALPENRA** — inspired by Switzerland: green valleys, forests, lakes, mountain roads, alpine villages, and snowy peaks at higher elevations.
5. **AURELIA** — the original South Mediterranean coastal city already under development. It remains part of LIVORA WORLD and will not be replaced by ANTEN.

These five regions are the approved high-level world concept, not five completed or currently playable cities. They will be developed one at a time in this order: **1) AURELIA** (already in progress), **2) ANTEN**, **3) ISTANORA**, **4) VANTARA CITY + GRAND ISLAND**, and **5) ALPENRA**. Their exact positions, scale, transport links, and travel distances still need map design and technical testing. Do not start building the later regions before the current region reaches its agreed milestone.

## AURELIA — first fictional city
AURELIA is a large fictional South Mediterranean coastal city with exactly five main districts:

1. **OLD AURELIA** — historic streets, traditional architecture, central square, fountain, clock tower, cafés, restaurants, shops, and street life.
2. **NOVA CENTER** — modern downtown, skyscrapers, offices, central business tower, shopping centre, and public plaza.
3. **BLUE HARBOR** — beaches, marina, seaside promenade, hotels, cafés, restaurants, and boat trips.
4. **GREEN HEIGHTS** — residential apartments and houses, parks, supermarkets, and neighbourhood spaces.
5. **EASTSIDE** — local market, sports ground, community square, and neighbourhood businesses.

The coastline runs along the south side. A connected road network links the districts. Exact scale, street geometry, landmarks, and travel distances remain to be designed and approved.

## Player and life systems — long-term vision
- Male and female player characters.
- Character creation with face, hairstyle, facial hair, and clothing choices.
- Proposed character age range: 14–60; age-appropriate design and safeguards must be specified before implementation.
- Starter wardrobe concept: two shirts, two pairs of trousers, and one pair of shoes.
- Movement, exploration, vehicles, buildings, shops, NPCs, and usable objects.
- Homes, furniture, cooking, food, showering, and entertainment.
- Jobs, salaries, businesses, shopping, and a balanced virtual economy.
- Social relationships, player-to-player marriage, and family systems, subject to safety and moderation design.
- Day/night cycle and seasonal updates.
- Optional real-money purchases only with transparent pricing, platform compliance, and appropriate protections.

## Multiplayer target
The design aspiration is 100–200 players in a city instance. This is not a guaranteed capacity. Networking architecture, server costs, moderation, latency, and load testing must determine the feasible number.

## Technology direction
- Evaluate a suitable full 3D engine for the production game; Unreal Engine 5 remains a candidate.
- Use GitHub for source control, project documentation, and change history.
- Use AI coding/content tools as assistants; review generated code, assets, and licences before use.
- Start with free tools and resources. Consider a GPU cloud workstation only when the prototype requires it.
- Keep cloud coding environments distinct from GPU workstations: a coding agent's cloud runtime does not automatically run a full Unreal Editor session.

## Milestone roadmap
1. Stabilise the small AURELIA playable slice.
2. Improve the player, camera, environment, and touch controls.
3. Build the opening flow: loading, account connection, character creation, and direct world entry.
4. Add a few buildings, NPCs, and simple interactions.
5. Prototype one home, one job, and a basic economy loop.
6. Design the complete LIVORA WORLD master map, including the five regions.
7. Expand regions incrementally, then research multiplayer and measure performance and server costs.
8. Optimise for target platforms after real-device testing.

## First playable milestone — definition of done
A small 3D street in OLD AURELIA that launches reliably, has a controllable character and camera, supports walking around the street, and can be saved, reopened, and tested. No full-world or multiplayer work should be treated as complete until built and validated.

## Project rules
- Build original content; do not copy GTA, PUBG, or another game's protected maps, code, characters, or assets.
- Use only assets with compatible licences and record their source/licence.
- Keep the project modular and version-controlled; make small testable changes.
- Do not claim features, player counts, platforms, or release dates until validated.
- The project owner approves major creative decisions; technical implementation must be tested before acceptance.

## Current status
The repository contains project documentation and a browser-based 3D prototype. It is not yet a complete standalone mobile game or a full Unreal Engine project. The prototype currently covers an early AURELIA environment, player movement, a main menu, and a first character-creation screen; further features and testing remain.
