Forslag til arkitektur, skrevet i pseudo-kode.

## Data

```
enum CardKind =
  forward, reverse, turn, flip, backup

enum TileKind =
  empty, wall, hole, belt, flag, repair

class Game =
  players: ArrayList<Player>
  robots: ArrayList<Robot>  
  board: Board
  deck: Deck

class Board =
  grid: Tile[height][width]
  flags, belts, repairs: ArrayList<Tile>
  loadingBays: ArrayList<Vector2>
  lasers: ArrayList<Transform>

class Tile =
  kind: TileKind
  subkind: int // 1..8 f.eks.
  transform: Transform

class Deck =
  stack, discarded: ArrayList<Card>

class Card =
  kind: CardKind
  value, priority: int

class Player =
  number: int
  robot: Robot
  cards: ArrayList<Card>
  ip: string
  port: int

class Robot =
  texture: Texture
  transform: Transform
  registers: ArrayList<Card>

class Transform =
  position: Vector2
  rotation: float
```

## Methods

### Deck
 - Deck() // fill stack with cards and shuffle
 - drawCard(): Card // (if empty stack: move discarded to stack, then shuffle); pop stack
 - discardCard(card) // add card to discarded pile
