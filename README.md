# PokymanGame
Console-based creature battle simulator built from an AP CSA project. Features turn-based combat, type-effectiveness mechanics, and proper OOP with encapsulation, ArrayList, and separation of concerns. Written in Java.

## What it does

Players select two creatures from a roster of five — Charizard, Umbreon, Suicune, Lucario, and Sceptile — and watch them battle in a turn-based arena. Each creature has unique stats (attack, defense, speed, element), and the outcome is determined by a type-effectiveness system: fire beats grass, grass beats ground, ground beats fire. The faster creature strikes first each round.

## What I improved beyond the class project

| Original (class version) | Current version |
|---|---|
| Five parallel arrays (`names[]`, `attack[]`, `defense[]`, `speed[]`, `element[]`) | A `Pokyman` class with private fields, constructor, and getters — proper encapsulation |
| All logic in a single file | Separated into `Pokyman` (data model), `Pokymans` (game logic), and `PokymansRunner` (entry point) |
| `determineWinner(int n1, int n2)` — passing array indices | `determineWinner(Pokyman first, Pokyman second)` — passing objects directly |
| Battle data stored in `double[]` arrays | Clear variable names (`c1HP`, `c2HP`) and object method calls |

## What I learned / demonstrated

- **Object-oriented design** — replacing parallel arrays with a proper class and `ArrayList<Pokyman>`
- **Encapsulation** — private fields with getter methods
- **Separation of concerns** — game logic separated from the runner
- **Java fundamentals** — loops, conditionals, collections, user input via `Scanner`

## How to run

```bash
javac Pokyman.java Pokymans.java PokymansRunner.java
java PokymansRunner
```
