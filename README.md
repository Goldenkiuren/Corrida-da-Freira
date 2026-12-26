# Corrida da Freira

*[Leia em português](README.pt-BR.md)*

[![C](https://img.shields.io/badge/language-C-A8B9CC?logo=c&logoColor=white)](main.c)
[![raylib](https://img.shields.io/badge/engine-raylib-black?logo=raylib&logoColor=white)](https://www.raylib.com/)
[![Windows | Linux](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-0078D6)](#getting-started)

**Corrida da Freira ("The Nun's Race") is a 2D platformer in which a nun fights her way
through eight levels to recover the relic hidden in each one.** She punches through walls,
throws objects at monsters, dodges spikes and reaches the portal at the end of every level.
The relics decide the ending: bring back all eight for the good one, miss any and see the
other. The game is in Portuguese, and the settings menu switches it to English.

My first game project, written in C with [raylib](https://www.raylib.com/) in 2023 by
Augusto Mattei Grohmann and [João Gabriel Pereira](https://github.com/jGp34).

![Level 1](docs/screenshot.png)

## How to play

### Controls

| Key | Action |
|---|---|
| `A` `D` / `←` `→` | Move |
| `W` / `Space` / `↑` | Jump: hold for a higher jump, up to 7 blocks |
| `S` / `↓` | Look down, to punch or throw downward |
| `Z` | Punch: breaks a block or kills a monster next to you |
| `X` | Super: throws an object that flies until it hits something |
| `R` | Restart the level |
| `Esc` | Pause menu: continue, save, settings, main menu, quit |
| `Enter` | Confirm in menus |

### The level

| You see | It is |
|---|---|
| Stone wall | Solid. Nothing gets through. |
| Cracked block | Solid, but a punch or a thrown object breaks it and leaves a coin behind. |
| Red spikes | Touching them costs a life. |
| Coin | Points, and the ammunition for your super. |
| Monster | Walks back and forth, turning around at walls and ledges. Touching one costs a life. |
| Relic | One per level. Collect all eight for the good ending. |
| Portal | Ends the level. |

### Lives, points and difficulty

You start with 3 lives and get one more for every level you finish. Losing a life restarts the
level: the coins, points and relic you collected in it are lost, and 100 more points with them.
Pressing `R` costs the same, but no life.

| Action | Points |
|---|---|
| Coin | 25 to 50, at random |
| Monster | 50 |
| Relic | 300 |
| Level finished | 250 |
| Death or restart | −100, and the level's points are lost |

| | **Easy** (default) | **Hard** |
|---|---|---|
| Monster speed | normal | double |
| Being hit | costs one life | game over |
| One super throw | 10 coins | 20 coins |

Up to 3 thrown objects can be on screen at once. The settings menu also has a **god mode**,
with infinite lives and free throws, and changing the difficulty there restarts the level.

### Saves

There are three save slots. *Novo Jogo* starts a new game in a slot, *Continuar* loads one, and
the pause menu saves the game exactly where it is. A game over deletes the slot.

### Skins

Finish the game with all eight relics to unlock the **Freira Celestial**: the same nun in a
royal-blue habit with gold trim. Pick her in *Skins*, from the main menu or the pause menu. The
unlock and your choice are kept in `skins.txt`, so they survive closing the game. *Formatar
Saves e Placar* (*Erase Saves and Scores*) in the settings locks her again.

### Scoreboard

*Placar* lists the 10 best runs: name, points, how the run ended (the level of a game over, or
which ending) and relics collected. When a run ends with a score that makes the list, you type
your name, up to 12 letters and numbers. Runs in god mode don't count. *Formatar Saves e
Placar* (*Erase Saves and Scores*) clears the list.

## How it works

```mermaid
flowchart LR
    A[Controls screen] --> B[Main menu]
    B --> C[Pick a save slot]
    C --> D[Level]
    D -- "portal" --> E{Last level?}
    E -- no --> D
    E -- "yes, 8 relics" --> F[Good ending]
    E -- "yes, fewer" --> G[Bad ending]
    D -- "hit, lives left" --> D
    D -- "no lives left" --> H[Game over]
```

The whole game is one C file, [main.c](main.c). The window is 1200×800: a 100-pixel bar at the
top and bottom for the HUD, and a 60×30 grid of 20-pixel squares in between, running at 60 FPS.

**Levels are text files.** Each `mapaN.txt` is that 60×30 grid drawn in characters, so you can
edit a level in any text editor. The bottom of level 1, where the nun starts:

```
#    C    C                                       ##########
#  ##########        C   C  C      C  C  C                 #
#                C              X#########X                #
#                    X####X                                #
#     J        Z                                           #
#  ###############                                         #
#XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX#
############################################################
```

| Character | Meaning |
|---|---|
| `#` | wall |
| `B` | breakable block |
| `X` | spikes |
| `C` | coin |
| `Z` | monster (up to 15 per level) |
| `J` | where the nun starts |
| `H` | the relic |
| `P` | the portal |
| space | empty |

The game counts the levels when it starts: it opens `mapa1.txt`, `mapa2.txt`, ... until a file
is missing. Adding `mapa9.txt` adds a ninth level, and the good ending then asks for nine
relics, so give it an `H`. Level *N*
uses the background `images/fundoN.png`, or `fundo1.png` if there is none.

## Getting started

### Requirements

- A C compiler (GCC or MinGW).
- **[raylib](https://www.raylib.com/)**, the graphics and audio library. It was tested with
  raylib 5.0.

### Build and run

The game loads its levels, images and sounds from the folder it runs in, so start it from the
repository folder.

**Linux**, with the [raylib release](https://github.com/raysan5/raylib/releases) unpacked in
`raylib/`:

```bash
gcc main.c -Iraylib/include raylib/lib/libraylib.a -lGL -lm -lpthread -ldl -lrt -lX11 -o corrida
./corrida
```

**Windows**, with raylib installed for MinGW:

```bash
gcc main.c -o corrida.exe -lraylib -lopengl32 -lgdi32 -lwinmm
corrida.exe
```

The game was first built with Code::Blocks on Windows, and [ojogo.cbp](ojogo.cbp) is that
project file.

## Project layout

```
main.c             the whole game: menus, saves, physics, monsters, drawing
mapa1-8.txt        the eight levels
images/            sprites, level backgrounds, controls screen and endings
music/             menu and level music
sfx/               sound effects and voice lines
ojogo.cbp          Code::Blocks project
```

## Limitations

- **The voice lines are only in Portuguese.** The English option translates all the text and
  the two images with words on them, but not the recorded voices.
- **Saves are plain text files** (`save1.txt` to `save3.txt`, `skins.txt`, `placar.txt` and
  `idioma.txt`) written next to the game. Only the pause menu writes the save slots.
- **The source is saved as Latin-1**, so the accents in its Portuguese comments may look broken
  in editors and on GitHub.

## License

The code is released under the [MIT License](LICENSE). Most of the art, music and sound effects
are not ours: they come from other authors and are not covered by it.
