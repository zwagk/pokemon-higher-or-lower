# Pokémon Higher or Lower

A Pokémon stat guessing game. Two Pokémon appear side by side — one stat is shown on the left, and you guess whether the right Pokémon's same stat is higher or lower. How long can you keep your streak going?

**[▶ Play it live](https://zwagk.github.io/pokemon-higher-or-lower)**

---

## How to play

1. Pick one or more generations (or hit **All Gens** / **🎲 Random Gen**)
2. The left Pokémon is your reference — its stat value is shown
3. Guess whether the right Pokémon's matching stat is **▲ Higher** or **▼ Lower**
4. Correct — the right Pokémon becomes the new reference and a new challenger appears
5. Wrong — game over, your streak ends

Ties count as correct.

---

## Features

- All 1,000+ Pokémon across Gen I–IX via PokéAPI
- Random stat each round — HP, ATK, DEF, SP.ATK, SP.DEF or SPE
- **Mega Evolutions** toggle in Options — megas are equally weighted with every regular Pokémon
- Live streak counter with all-time best tracked per session
- Same generation and options selection as Pokéstat Roulette
- No install, no build step — open `index.html`

---

## Running locally

```bash
git clone https://github.com/zwagk/pokemon-higher-or-lower
cd pokemon-higher-or-lower
# Open index.html in any modern browser
```

Requires an internet connection for PokéAPI data and sprites.

---

## Tech

Single-file vanilla HTML/CSS/JS. No framework, no build step, no dependencies.

Data from [PokéAPI](https://pokeapi.co). Sprites from the [PokeAPI sprites repo](https://github.com/PokeAPI/sprites).

Pokémon is © Nintendo / Creatures Inc. / GAME FREAK inc. This project is unofficial and unaffiliated.

---

Made by [zwagk](https://github.com/zwagk)
