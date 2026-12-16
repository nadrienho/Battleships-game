# Battleships

A Battleships game written in Java, with a command-line version and a Swing GUI. Each player can be a human or the computer, and the computer can use one of four strategies, from random guessing to a smart search.

## Features

- Three game modes: human vs human, human vs computer, computer vs computer
- Two interfaces: command line (CLI) and a Swing GUI
- Three board sizes: tiny (5x5), small (10x10) and big (15x15), each with its own fleet
- Five ship types: aircraft carrier, battleship, destroyer, submarine and aeroplane
- Four computer strategies:
  - **RandomStrategy:** fires at random squares it has not tried yet
  - **BasicStrategy:** after a hit, fires at the squares next to it
  - **BetterStrategy:** after hits in a line, keeps firing along that line to finish the ship
  - **BestStrategy:** keeps track of every place each remaining ship could still be, and rules places out after every miss, hit and sink

## Design

- `AbstractGame` and `AbstractPlayer` hold the shared game logic. The CLI and GUI versions extend them, so the rules are written once.
- `ComputerPlayerStrategy` is an interface, so computer strategies can be swapped without changing the player code (Strategy pattern).
- `BoardFactory` builds each board size with the right fleet (Factory pattern).
- Ships are placed at random, and a custom `FailedToPlaceShipException` lets the board retry when a placement does not fit.

## How to run

You need a recent Java JDK.

**In IntelliJ IDEA:** open the `Battleships` folder, then run `battleships.gui.GUIGameLauncher` for the GUI or `battleships.cli.CLIGameLauncher` for the command line.

**From the terminal:**

```bash
cd Battleships
javac -d out $(find src -name "*.java")
java -cp out battleships.gui.GUIGameLauncher   # GUI
java -cp out battleships.cli.CLIGameLauncher   # command line
```

To change the game mode, board size or computer strategy, edit the settings at the top of the launcher file you are running.
