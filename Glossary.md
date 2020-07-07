# Glossary

* **Pawn**: a movable object that can optionally be associated to a _Tile_ (e.g. a chess queen or king);
* **Tile**: a logical location of the _Board_ that can optionally be associated to a _Pawn_ (e.g. a chess square);
* **Board**: a set of logically structured _Tiles_ (e.g. a chess board);
* **Board State**: the current state of the _Board_, that is how pawns are positioned on _Tiles_ (e.g. a particular configuration of a chess board);
* **Game Flow**: the definition of game phases (e.g. turns, turn structure, stages);
* **Game State**: global state of a particular game, including _Board State_ and other game specific information (e.g. chess board state + player to move + castling permissions + ...);
* **Move**: an operation that changes the current _Game State_ and that comprises 0 or more modification of the _Board State_ (e.g. castling);
* **Player**: an external entity capable of performing _Moves_ on the _Board_ (e.g. the white/black player);
* **Game Ending Conditions**: a concept that decides, after making a _Move_, if the game should end and in that case what the result should be;
* **Ruleset**: a concept that defines game end conditions and, at any moment, which _Moves_ are available for each _Player_;
* **Game Description**: a definition of a _Ruleset_, _Board_ and _Tiles_ structure, number of _Players_, along with their features.