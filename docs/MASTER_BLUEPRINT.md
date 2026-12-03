# LIVORA — Master Development Blueprint

## Product identity
- **Name:** LIVORA
- **Tagline:** Your World. Your Life. Your Story.
- **Genre:** Original 3D open-world life simulation
- **Initial development target:** PC prototype; assess Android/iOS after performance testing. Console support is a later possibility, not a launch promise.
- **Creative direction:** Realistic-feeling Mediterranean urban life, social freedom, meaningful everyday activities, and player-created stories.

## AURELIA — first fictional city
AURELIA is a large fictional South Mediterranean coastal city with exactly five main districts:

1. **OLD AURELIA** — historic streets, traditional architecture, central square, fountain, clock tower, cafés, restaurants, shops, and street life.
2. **NOVA CENTER** — modern downtown, skyscrapers, offices, central business tower, shopping centre, and public plaza.
3. **BLUE HARBOR** — beaches, marina, seaside promenade, hotels, cafés, restaurants, and boat trips.
4. **GREEN HEIGHTS** — residential apartments and houses, parks, supermarkets, and neighbourhood spaces.
5. **EASTSIDE** — local market, sports ground, community square, and neighbourhood businesses.

The coastline runs along the south side. A connected road network links the districts. Exact scale, street geometry, landmarks, and travel distances remain to be designed and approved; illustrative map measurements are not final specifications.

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
- Evaluate Unreal Engine 5 as the primary 3D engine.
- Use GitHub for source control, project documentation, and change history.
- Use AI coding/content tools as assistants; review generated code, assets, and licences before use.
- Start with free tools and resources. Consider a GPU cloud workstation only when the prototype requires it.
- Keep cloud coding environments distinct from GPU workstations: a coding agent's cloud runtime does not automatically run a full Unreal Editor session.

## Milestone roadmap
1. Confirm the visual direction and a practical technical scope.
2. Build a small, polished, playable slice of OLD AURELIA.
3. Add one player character, camera, movement, and basic animation.
4. Add a few buildings, NPCs, and simple interactions.
5. Prototype one home, one job, and a basic economy loop.
6. Add vehicles and expand the environment incrementally.
7. Research and prototype multiplayer; measure server and performance costs.
8. Expand the five-district city and optimise for target platforms.

## First playable milestone — definition of done
A small 3D street in OLD AURELIA that launches reliably on the development machine, has a controllable character and camera, supports walking around the street, and can be saved, reopened, and tested. No full-city or multiplayer work should be treated as complete until this milestone is stable.

## Project rules
- Build original content; do not copy GTA, PUBG, or another game's protected maps, code, characters, or assets.
- Use only assets with compatible licences and record their source/licence.
- Keep the project modular and version-controlled; make small testable changes.
- Do not claim features, player counts, platforms, or release dates until validated.
- The project owner approves major creative decisions; technical implementation must be tested before acceptance.

## Current status
Planning baseline only. This repository currently contains project documentation; it does not yet contain an Unreal Engine project or a playable build.