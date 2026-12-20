<div align="center">

<a href="https://filip-kocho.github.io/Rogue-Miners/RogueMiners.html"><img src=".github/assets/banner.png" alt="Rogue Miners: Mine by day, steal and sabotage by night" width="100%"></a>

<a href="https://filip-kocho.github.io/Rogue-Miners/RogueMiners.html"><img src="https://img.shields.io/badge/Play-in%20your%20browser-f08a3c?style=flat-square&labelColor=1a1030" alt="Play in your browser"></a> <img src="https://img.shields.io/badge/Players-2%E2%80%934-4b3b73?style=flat-square&labelColor=1a1030" alt="Players: 2–4"> <img src="https://img.shields.io/badge/Built%20with-JavaScript-4b3b73?style=flat-square&labelColor=1a1030" alt="Built with: JavaScript"> <img src="https://img.shields.io/badge/Status-in%20playtesting-4b3b73?style=flat-square&labelColor=1a1030" alt="Status: in playtesting">

**[Play now](https://filip-kocho.github.io/Rogue-Miners/RogueMiners.html)** · [How to play](#how-to-play) · [Run it yourself](#run-it-yourself) · [Development](#development)

</div>

## About

> *Honest work by day. Honest-ish work by night.*

Beneath the five shifting suns of the old mountain lie veins of gems so bright they glow through the rock. Rival mining guilds came for honest work: dig by Sunrise, trade at Noon, sign the Bank's contracts by Sunset.

Roll your miners and assign them across the five shifts of the day — Sunrise, Morning, Noon, Afternoon and Sunset — to mine gems, fulfil Bank contracts, recruit Bandits, trade at the Market and plan at the Tavern. At night, play thief cards to steal, sabotage and guard, while keeping your reputation clean enough to win.

| Players | 2–4 |
| --- | --- |
| **Type** | Worker placement, Deck building |
| **Ways to play** | Shared screen<br>Computer players<br>Local network, in the portable Windows version |
| **Built with** | JavaScript, HTML, CSS |

## Screenshots

| Planning the five shifts of the day | Choose your rival guilds |
| --- | --- |
| <img src=".github/assets/screenshot-2.jpg" alt="Planning the five shifts of the day"> | <img src=".github/assets/screenshot-1.jpg" alt="Choose your rival guilds"> |

## Features

- Two sides to every round: honest work by day, thieves by night
- Five mining sectors and five shifts in each day
- Permanent Bandit and Thief guilds
- A reputation system that makes every crime a risk
- Several different ways to win

## How to play

1. **Planning.** Draw action cards, roll your miners and assign them.
2. **Day Shift.** From Sunrise to Sunset, mine gems, complete Bank contracts, recruit Bandits, and visit the Market and the Tavern.
3. **Night Shift.** Play thief cards to steal, sabotage and guard.
4. **Clearing.** The board refreshes and the next round begins.

Full rules: [Rogue Miners Rulebook](https://filip-kocho.github.io/Rogue-Miners/RogueMiners_Rulebook.html).

## Run it yourself

The quickest way is to **[play online](https://filip-kocho.github.io/Rogue-Miners/RogueMiners.html)**. To run your own copy:

Download or clone the repository and open `RogueMiners.html` in a browser. There is nothing to install, and it works without an internet connection.

## Development

The game is plain HTML, CSS and JavaScript with no build step. On Windows, two scripts make the extras:

```powershell
.\Build-Portable.ps1     # portable Windows version with local-network play
.\Build-Rulebook.ps1     # printable rulebook
```

### Project structure

| Path | What it holds |
| --- | --- |
| `RogueMiners.html` | The game |
| `_data/` | Card data |
| `_*_icons/`, `_day_shifs/`, `_player_markers/` | Artwork |
| `sounds/` | Music and sound effects |
| `RogueMinersLauncher.cs` | Portable Windows launcher |

### Documentation

- [Design overview: mechanics, phases and goals](docs/DESIGN.md)

## Status

In active development. This digital version is used to playtest and balance the design before the physical board game.

Found a bug or have an idea? [Open an issue](https://github.com/filip-kocho/Rogue-Miners/issues).

## Tekton Games

Part of **[Tekton Games](https://filip-kocho.github.io/tekton-games/)**, a collection of original strategy board games playable in the browser: [Chronotechnia](https://github.com/filip-kocho/chronotechnia) · [Quantum Flux](https://github.com/filip-kocho/Quantum-Flux) · [Rogue Miners](https://github.com/filip-kocho/Rogue-Miners) · [The Mirrors](https://github.com/filip-kocho/The-Mirrors) · [Tides of Ruin](https://github.com/filip-kocho/Tides-of-Ruin) · [Hesperia](https://github.com/filip-kocho/Hesperia) · [Sephturica](https://github.com/filip-kocho/Sephturica) · [Cardice](https://github.com/filip-kocho/cardice).

## Credits and license

Music and sound sources: [sounds/SOURCES.md](sounds/SOURCES.md).

Game design, rules and artwork © Filip Kochoski. All rights reserved. You are welcome to play; please ask before reusing or redistributing any part of it.
