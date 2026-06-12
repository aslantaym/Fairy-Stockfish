# Harbor, Water, Land, And Objective Rules

This engine extension adds terrain-aware movement and shared objective squares
to configurable Fairy-Stockfish variants.

## Variant Configuration

Add these optional keys to a variant in `variants.ini`:

```ini
waterRegion = c2 c3 c4
harborRegionWhite = b2
harborRegionBlack = d4
objectiveRegion = b3 c3 d3
objectiveWin = true
objectiveSettleOnLoad = true
objectiveValue = 0
```

- `waterRegion` defines every water square.
- Every board square outside `waterRegion` is land. There is no separate
  `landRegion` key.
- `harborRegionWhite` and `harborRegionBlack` define fixed, color-specific
  harbor squares.
- `objectiveRegion` defines shared objective squares that either player can
  own.
- `objectiveWin` controls whether owning every objective ends the game. It
  defaults to `true`.
- `objectiveSettleOnLoad` controls whether objectives occupied by the side to
  move are captured while loading a FEN. It defaults to `true`.
- `objectiveValue` adds a middlegame and endgame evaluation bonus for each
  owned objective. A piece currently staging an uncaptured objective receives
  half this value. It defaults to `0`.
- Terrain rules are disabled when `waterRegion` is empty.
- The objective win rule is disabled when `objectiveRegion` is empty.

Harbors must be land squares adjacent to water. Adjacency includes horizontal,
vertical, and diagonal neighbors. The engine derives all shore squares from the
water layout; there is no `shoreRegion` key.

Objective squares may be on land, water, or a harbor. Avoid placing objectives
on permanent wall squares because walls cannot capture objectives.

## Terrain Movement

Terrain rules apply to movement, captures, attacks, checks, promotions, and en
passant.

### Land To Land

A move between two land squares is legal only when its movement path does not
cross water.

For example, a rook cannot move from one land shore to another through water.
Leaping pieces still leap normally because they have no traversed sliding path.

### Land To Water

A piece may enter water only when:

1. It starts on a harbor belonging to that piece's color.
2. Every traversed square after the harbor is water.

A White piece cannot enter water from a Black harbor, and a Black piece cannot
enter water from a White harbor. Harbor ownership is fixed by configuration; it
does not change when an enemy piece occupies the harbor.

### Water To Water

A piece may move within water when its entire movement path remains in water.

### Water To Land

A piece may leave water onto any shore square when every intermediate square is
water. The exit shore does not need to be that player's harbor.

A shore is any land square horizontally, vertically, or diagonally adjacent to
water.

### Drops

Piece drops cannot be made directly onto water. Drops onto legal land squares,
including shores, harbors, and land objectives, follow the variant's normal
drop rules.

## Captures

Normal piece captures use the same terrain rules as quiet moves:

- A land piece cannot capture into water unless it enters from its own harbor.
- A water piece can capture another piece in water along a water-only path.
- A water piece can capture onto a shore when its exit path is otherwise legal.
- Sliding attacks cannot pass through terrain that the attacking piece could
  not legally traverse.

Whether captured pieces go into a hand is controlled separately by
`capturesToHand`; it is not part of the terrain rule.

## Objective Capture

Objectives begin neutral unless ownership is supplied in FEN.

Any non-wall piece can capture an objective. Capturing is delayed:

1. A player moves a piece onto an objective.
2. The opponent receives a full turn and may remove that piece.
3. If the piece survives, the objective is captured at the start of the
   occupying player's next turn.

Moving onto an objective never captures it immediately.

Additional ownership rules:

- A player captures every objective occupied by their pieces when their turn
  begins.
- Ownership remains after the capturing piece leaves.
- An opponent captures an owned objective back by occupying it and surviving
  until the start of their next turn.
- Capturing an opponent-owned objective transfers ownership directly to the
  new player.
- Objective ownership changes reset the rule-50 counter.
- Loading a position settles objectives for the side to move when
  `objectiveSettleOnLoad` is enabled, using the same start-of-turn rule.

## Win Condition

A player wins immediately when they own every square in `objectiveRegion` and
`objectiveWin` is enabled.

Merely occupying all objectives is not enough. Each objective must have passed
the delayed start-of-turn capture step and be owned by that player.

The engine treats this as a mate-valued immediate game result and generates no
further legal moves from the won position.

## Objective FEN Field

Variants with `objectiveRegion` write an extra FEN field after castling and en
passant and before check-count or halfmove fields.

```text
board side castling en-passant objectives halfmove fullmove
```

Examples:

```text
-                 No owned objectives
w:b3,c3           White owns b3 and c3
b:d3              Black owns d3
w:b3;b:d3         White owns b3 and Black owns d3
```

Complete example:

```text
5/4k/1R3/5/K4[] w - - w:b3 0 2
```

The ownership field is optional on input for compatibility with older FENs. If
omitted, objectives begin neutral. Engine output always includes the field when
the variant has objectives.

Invalid ownership fields are rejected when they contain malformed squares,
duplicate squares, duplicate color sections, off-board squares, or squares not
listed in `objectiveRegion`.

Objective ownership is included in the position hash, so otherwise identical
boards with different owners are different positions for repetition and
transposition-table purposes.

## Harbortest Rules

The included `harbortest` variant uses:

```ini
[harbortest:chess]
maxRank = 5
maxFile = e
startFen = 4k/5/5/5/K4[] w - - - 0 1
pocketSize = 4
pieceDrops = true
capturesToHand = true
castling = false
doubleStep = false
promotionRegionWhite = *5
promotionRegionBlack = *1
waterRegion = c2 c3 c4
harborRegionWhite = b2
harborRegionBlack = d4
objectiveRegion = b3 c3 d3
```

Its terrain is:

- Water: `c2 c3 c4`
- White harbor: `b2`
- Black harbor: `d4`
- Shared objectives: `b3 c3 d3`

The `c3` objective is in water. The `b3` and `d3` objectives are land shore
squares.

## Loading The Variant

Validate a configuration:

```powershell
stockfish.exe check variants.ini
```

Load it when starting the engine:

```powershell
stockfish.exe load variants.ini
```

Then select it through UCI:

```text
uci
setoption name UCI_Variant value harbortest
isready
position fen 4k/5/5/5/K4[] w - - - 0 1
go perft 1
```

For the local browser tester, double-click:

```text
C:\Users\aslan\OneDrive\Desktop\StockfishTest\StartTester.bat
```

The tester opens at `http://127.0.0.1:3037`.
