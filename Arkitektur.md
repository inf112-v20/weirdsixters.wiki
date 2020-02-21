Forslag til arkitektur, skrevet i pseudo-kode.

## Assumptions

- Lasers never look at each other (across the map). One laser source per ray.

## Data

```
class Game =
  players: ArrayList<Player>
  robots: ArrayList<Robot>
  board: Tile[height][width]
  deck: Deck

enum TileKind =
  empty, wall, laserWall, hole, belt, gear, flag, wrench

class Tile =
  kind: TileKind
  level: int // belt speed, laser count, wall count, flag number
  direction: Vector2 // belts, walls
  rotation: float // turning belts, gears

class Deck =
  stack, discarded: ArrayList<Card>

enum CardKind =
  forward, reverse, turnLeft, turnRight, flip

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

class Transform =
  position, direction: Vector2
```

## Methods

### Deck
- Deck() // fill stack with cards and shuffle
- drawCard(): Card // (if empty stack: move discarded to stack, then shuffle); pop stack
- discardCard(card) // add card to discarded pile