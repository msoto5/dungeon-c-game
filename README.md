# Dungeon-C-Game

A turn-based text adventure for the terminal, written in C. The player explores a castle of 14 rooms spread over an attic, a main floor and a dungeon, collects objects, opens locked doors and has to defeat the Dusk King. The time of day changes what can be seen and what can happen.

It was developed in 2022 by a team of four students for Programming Project university course.

## Requirements

- Linux on x86-64. The screen library, `libscreen`, was provided by the course teachers and is included only as a precompiled binary (`lib/libscreen.a`) for that platform.
- GCC and Make.
- (Optional) Valgrind for the memory-check targets, and Doxygen with Graphviz to generate the code documentation.

## Build and run

```bash
make
./juego map.dat
```

`make run` starts the game in the same way. To write every executed command and its result to a file, add `-l`:

```bash
./juego map.dat -l file.log
```

The game reads commands from standard input, so it can also replay a script. Two short examples are included:

```bash
make runcmd1    # ./juego map.dat < partida1.cmd
make runcmd2    # ./juego map.dat < partida2.cmd
```

`make sclean` removes the executables and object files.

## Commands

Commands and object names are not case-sensitive.

| Command | Short form | Action |
| --- | --- | --- |
| `move <direction>` | `m` | Move `north`, `south`, `east`, `west`, `up` or `down` (or the initial letter) |
| `inspect space` | `i s` | Describe the current room, if it is lit |
| `inspect <object>` | `i` | Describe an object |
| `take <object>` | `t` | Pick up an object |
| `drop <object>` | `d` | Leave an object in the current room |
| `use <object>` | `u` | Use an object, such as food, armour or a bed |
| `open <door> with <key>` | `o` | Unlock a door |
| `turnon <object>` | `ton` | Light a torch or candle you are carrying; the room must have a fire |
| `turnoff <object>` | `toff` | Put out a torch or candle you are carrying |
| `attack` | `a` | Fight a round against the enemy in the room |
| `save` | `s` | Save the game to `savedata.dat` |
| `load savedata.dat` | `l` | Load the saved game |
| `exit` | `e` | Quit |

## Main mechanics

- **Day and night:** most rooms are lit by day and dark at night. Each object is visible either in the light or in the dark, so some can only be found at night. Sleeping in a bed switches between day and night, and the change can also happen at random.
- **Light:** carrying a lit torch or candle illuminates a dark room.
- **Combat:** each round is decided at random. The player hits 40% of the time, or 60% when carrying a regular sword, and takes damage on a miss. Some enemies and one of the swords can deal critical hits for double damage.
- **Random events:** after a command, the player may step on a trap, be attacked by a rat, get lost and return to the starting room, or find an object that has moved. These events only take effect at night.
- **Puzzles:** some paths open only when the right object is used or left in the right room.

The full manual is in [`doc/manual.txt`](doc/manual.txt). [`doc/Optimal_path.txt`](doc/Optimal_path.txt) is a walkthrough and contains spoilers.

## Code structure

| Module | Responsibility |
| --- | --- |
| `game_loop` | Entry point, program arguments, main loop and command log |
| `command` | Reading and parsing of the player's input |
| `game` | Game state and implementation of the commands and events |
| `game_managment` | Loading of the world from a data file, and saving |
| `game_rules` | Random choice of events |
| `dialogue` | Messages shown after each command, event or error |
| `graphic_engine` | Drawing of the map, status, messages and help on top of `libscreen` |
| `space`, `link`, `object`, `player`, `enemy` | Entities of the game |
| `inventory`, `set` | Player's inventory and the identifier set it is built on |

Sources are in `src/`, headers in `include/` and tests in `test/`. The world is not hard-coded as a whole: rooms, objects, enemies and connections are described in `map.dat`, a text file with one element per line, while specific puzzles and special objects are handled in the code. The project compiles with `-Wall -ansi -pedantic`.

To generate the code documentation in `doc/html`, run `make doxygen`.

## Tests

There are ten test programs, one for each of these modules: `space`, `link`, `object`, `player`, `enemy`, `inventory`, `set`, `game`, `dialogue` and `game_rules`.

```bash
make all_test       # build all of them
./space_test        # run every test of a module
./space_test 3      # run a single test
make vspace_test    # run a module's tests under Valgrind
```

Each program prints `PASS` or `NOT PASS` for every check and the percentage passed. `game_rules_test` is statistical: it prints the observed frequency of each event for comparison with the expected one, and its optional argument is the number of draws.

