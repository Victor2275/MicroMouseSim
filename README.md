# Micromouse Simulator

A Java simulator for [micromouse](https://en.wikipedia.org/wiki/Micromouse), the competition where a small robot has to find its way to the center of a 16x16 maze.

The mouse starts in the bottom-left corner knowing nothing about the maze. It only learns the walls of squares it has visited, re-plans before every move, reaches the center, then drives back to the start. It makes five round trips, so you can watch the route improve as it learns the maze.

Write-up: [victorgusev.com/projects/micromouse-simulator](https://victorgusev.com/projects/micromouse-simulator)

## Run it

Needs Java. From the repository folder:

```
java -jar MicroMouseSim.jar
```

Or from source:

```
javac *.java
java Main
```

To try another maze, replace the contents of `Maze.txt`, keeping the same 16x16 text format.

## How it works

The solver is a flood fill. Goal squares get distance 0, their open neighbors 1, and so on outward until every reachable square has a distance. The mouse moves to a neighbor with a lower distance, senses the walls there, and the fill runs again.

| File | What it does |
|---|---|
| `Main.java` | The run loop: solve, move, repaint |
| `Maze.java` | Loads the maze, tracks discovered walls, runs the flood fill |
| `Mouse.java` | The mouse's position and movement |
| `Square.java` | The four walls of one square |
| `MyFrame.java`, `MyPanel.java` | The Swing window |
