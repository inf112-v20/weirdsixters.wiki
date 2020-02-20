Forslag til arkitektur, skrevet i pseudo-kode.

## Assumptions

- Lasers never look at each other (across the map). One laser source per ray.

## Data

```
enum CardKind =
  forward, reverse, turn, flip, backup

enum TileKind =
  empty, wall, hole, belt, gear, flag, wrench

class Game =
  players: ArrayList<Player>
  robots: ArrayList<Robot>  
  board: Board
  deck: Deck

class Board =
  grid: Tile[height][width]
  belts, flags, wrenches: ArrayList<Tile>
  loadingBays: ArrayList<Vector2>
  lasers: ArrayList<Laser>

class Tile =
  kind: TileKind
  value: int // belt=[0,1], gear=[-1,1], flag=[0..3], wall=[0..7]
  transform: Transform

class Deck =
  stack, discarded: ArrayList<Card>

class Card =
  kind: CardKind
  value, priority: int

class Player =
  name, networkSocket, etc...
  cards: ArrayList<Card>
  robot: Robot

class Robot =
  transform: Transform
  texture: Texture
  registers: Card[5]
  health: int

class Laser =
  transform: Transform
  isDouble: bool

class Transform =
  position: Vector2
  rotation: float
```

## Methods

### Game
- importTilemap(map): Tile[][] // converts tilemap to grid of tiles

### Deck
- Deck() // fill stack with cards and shuffle
- drawCard(): Card // (if empty stack: move discarded to stack, then shuffle); pop stack
- discardCard(card) // add card to discarded pile

### Board
- Board(Tile[][])
- getTile(position): Tile
- isWall(position, fromDir): bool // returns true if kind==wall and wall is facing fromDir

### Tile
- texture(): int // returns spritesheet index (from wallTextureIndex, etc.)
- wallTextureIndex() // lookup-table from tile.value

### Transform
- direction(): Vector2 // returns a normalized direction
- rotation(): float // returns the orientation in radians
