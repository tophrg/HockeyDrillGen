# 🏒 HockeyDrillGen

A tool for generating personalized hockey training drills and practice routines.

## Overview

HockeyDrillGen helps players, parents, and coaches create customized hockey
practice plans tailored to age, skill level, focus area, available space and
equipment, and how much energy you've got today. It's a single-page web app —
no install, no build step, no internet required.

## Getting Started

Open `index.html` in any browser. That's it.

## How It Works

Pick your session settings:

1. **Age Group** — U7 through Adult
2. **Current Level** — Beginner, Intermediate, Advanced, or Elite
3. **Primary Focus** — Stickhandling, Shooting, Passing, Footwork & Agility, or All-Around
4. **Practice Length** — 15 to 90 minutes
5. **Available Space** — small (driveway/garage), medium (yard/sport court), or large (rink)
6. **Energy Today** — low, medium, or high
7. **Equipment & Options** — stick work, ball **or** puck, cones, and net **or** rebounder

Hit **Generate My Practice Plan** and get a timed session with a warm-up,
focus-matched main drills, a game-speed finisher, and a cooldown — each with a
description and a coach's tip. Use **Shuffle Drills** for a fresh mix of the
same session, or **Print Plan** for a rink-bag copy.

## Personalization Rules

- Drills are filtered by the equipment you selected and the space you have —
  no net means no net drills; a rebounder unlocks passing and one-timer work.
- Ball vs. puck tailors the drill instructions and coaching tips.
- Level gates harder drills (with a stretch drill one level up once you're past
  beginner), and younger age groups get shorter drill blocks.
- Low-energy days drop the max-effort drills; high-energy days lean into them.
- Warm-up, finisher, and cooldown time scales with the session length, and the
  plan always adds up to exactly your chosen practice length.

## Tech

Plain HTML/CSS/JavaScript in one file. The drill library and generator logic
live in `index.html` — add drills to the `DRILLS` array to extend it.

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open
issues for bugs and feature requests.
