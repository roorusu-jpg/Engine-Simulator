# Engine Simulator — Development Roadmap

## Product direction
A realistic-feeling, free-form engine and vehicle simulator. This is not a company-management game. The player starts in a small personal garage and can freely design, modify, install, tune, and test engines and vehicles.

## Confirmed design decisions
- Japanese-first responsive browser UI; iPad performance is a priority.
- 2D menus and data panels plus interactive 3D views.
- Real-world vehicle references alongside preset original fictional vehicles.
- Engine design combines numeric specifications and visual component assembly.
- Engine types: inline, V, flat/boxer, rotary, W, VR, hybrid powertrain, electric motor.
- Forced induction and fuel options are planned as selectable categories.
- Approximate game simulation, not full CFD or validated real-engine engineering.
- Multiple engines can be installed in one vehicle, with individual on/off controls and configurable mounting positions.
- Free-experiment parts mode allows broad combinations; this is a gameplay rule, not a claim of real-world fitment.
- Browser-only multi-slot saves plus JSON import/export; no cloud database planned.
- Sound is intentionally postponed until a later development phase.
- No collision damage; engine and tire wear may be simulated separately.

## Milestones
1. Foundation: responsive navigation, garage concept car, engine specification editor, local save slots, JSON data exchange.
2. Engine lab: richer engine parameters, performance curves, 3D engine assembly/exploded view.
3. Parts and tuning: part catalog, batch installation preview, ECU, cooling and exhaust.
4. Vehicle setup: drivetrain, gearbox, tires, brakes and suspension.
5. Driving tests: simplified vehicle dynamics, cameras, touch controls, test courses and telemetry.
6. Comparison, polish, performance optimization and later audio.

## Current prototype status
Milestone 1 is in progress. The current 3D car is a procedural placeholder model. Engine output values are simplified gameplay estimates and should be labeled accordingly.
