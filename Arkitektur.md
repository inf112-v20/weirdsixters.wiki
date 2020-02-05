Forslag til arkitektur, skrevet i "pseudo-kode"/Nim.

## Typer

```nim
type
  TileKind = enum
    road
    wall
    whatever

  Color = tuple
    r, g, b: float

  Vec2 = tuple
    x, y: int

  Board = array[2, TileKind]

  Player = object
    pos: Vec2

  Game = object
    board: Board
    player: Player
```

## Logikk

### Foreløpig "brikke" bevegelse

```nim
case event.kind
of KEY_PRESSED:
  game.player.pos += dir
```

## Presentasjonslag

### Renderer

```nim
proc newRenderer(boardSize: Vec2)
proc drawTile(kind: TileKind)
proc drawBoard(board: Board)
proc drawPlayer(color: Color; pos: Vec2)
```
