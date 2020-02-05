Forslag til arkitektur, skrevet i "pseudo-kode"/Nim/Java.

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

  Board = array[boardSize, TileKind]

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

```java
class Renderer {
  Renderer(Vec2 boardSize);
  void drawBoard(Board board);
  void drawTile(TileKind kind, Vec2 pos);
  void drawPlayer(Color color, Vec2 pos);
}

```
