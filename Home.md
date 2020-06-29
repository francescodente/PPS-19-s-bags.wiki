# Welcome to the PPS-19-s-bags wiki!

## Glossary

* **Pawn**: a movable object that can optionally sit on a tile (e.g. a chess queen or king).
* **Tile**: a logical location of the board that can contain 0 or more pawns (e.g. a chess square).
* **Board**: a set of logically structured tiles (e.g. a chess board).
* **Player**: an external entity capable of performing actions on the Board.
* **Action**: an operation made by a Player that changes the current Game State (e.g. moving a pawn, ending a turn).
* **Board State**: the current state of the board, that is pawns that sit on tiles and other game-specific data (e.g. a particular configuration of a chess board).
* **Game State**: global state of a particular game, including board state, players states.
* **Turn**: a finite list of actions, the last one of each is an "end turn" action.
* **Ruleset**: a concept that defines, at any moment, which actions are available for each player.
* **Game**: a definition of a Ruleset, Board and Tiles structure, number of Players, along with their features.