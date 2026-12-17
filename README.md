# UltimateTicTacToe.io

Online two-player **Ultimate Tic-Tac-Toe** built in Unity with Netcode for GameObjects. One player hosts, the other joins, and the server decides who is X and who is O, enforces turns, and moves a spotlight to the board you're allowed to play next.

![How Ultimate Tic-Tac-Toe works: each move sends your opponent to the matching small board](docs/rules.gif)

*The rules, animated. This is an explainer drawn for the README, not a recording of the game.*

## The rules in four lines

1. The board is nine small tic-tac-toe boards laid out in a 3 × 3 grid.
2. The square you pick inside a small board decides **which small board your opponent must play in next**. Top-right square, top-right board.
3. Get three in a row on a small board and you win that board.
4. Win three small boards in a row to win the game. If you're sent to a board that's already won, you can play anywhere.

It turns a solved kids' game into one where every move is also a decision about where your opponent goes next.

## How the code works

This repository holds the game's C# scripts. Each one is a Unity component:

| Script | What it does |
| --- | --- |
| [`GameManager.cs`](GameManager.cs) | Holds the turn (`xTurn`), the nine small boards and the game-over state. When a client connects, the server assigns it X or O. `SetZoneActive` marks the one small board the next player must use. |
| [`PlayerScript.cs`](PlayerScript.cs) | One per connected player. Reads mouse clicks with the Input System, turns the click into a world position, and asks the server to place a piece through a `ServerRpc`. The server only spawns the piece if it's that player's turn and the game isn't over, then flips the turn. |
| [`ZoneScript.cs`](ZoneScript.cs) | One per square. When an X or O piece lands on it (a physics collision), it records the mark and tells the `GameManager` which small board is next, matching the square's name. |
| [`WinChecker.cs`](WinChecker.cs) | One per small board. Checks its nine squares for three in a row (rows, columns and diagonals) and marks the board as won by X or O. |
| [`LargerGameScript.cs`](LargerGameScript.cs) | State for one small board: whether it's the active board and whether X or O has won it. |
| [`LightController.cs`](LightController.cs) | Spawns a networked light once and moves it over the active small board every frame, so both players can see where the next move has to go. |

```mermaid
sequenceDiagram
    participant P as Player (client)
    participant S as Server
    participant Z as Square (ZoneScript)
    participant G as GameManager
    P->>S: click → clientSpawnPieceServerRpc(position)
    S->>S: is it this player's turn and the game still on?
    S-->>P: spawn X or O piece for everyone
    Z->>G: piece landed → SetZoneActive(next board)
    G-->>P: spotlight moves to the next board
```

## Running it

Only the scripts are in this repository, so you'll need to rebuild the scene around them:

1. Create a Unity project and add the **Netcode for GameObjects**, **Input System** and **TextMeshPro** packages.
2. Add an Input Actions asset named `PlayerControls` with a `Gameplay` map and a `Click` action bound to the left mouse button, and generate its C# class.
3. Build the board: a `GameManager` object whose nine children are the small boards (`LargerGameScript` + `WinChecker`), each with nine square children (`ZoneScript`, tagged `Square`).
4. Make X and O piece prefabs (tagged `X` and `O`) with `NetworkObject` and a collider, and register them in the `NetworkManager`'s prefab list along with the light prefab.
5. Add `PlayerScript` to the player prefab, start one instance as host and one as client.

## Built with

Unity · C# · Netcode for GameObjects · Input System · TextMeshPro
