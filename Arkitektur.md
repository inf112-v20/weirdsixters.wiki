Forslag til arkitektur, skrevet i pseudo-kode.

## Funksjoner

### Game
- networkEvent = players.add(ip, port)
- keyDown = players.local.move()
- render =
  - renderer.drawBoard()
  - for p in players: renderer.drawSprite(p.sprite, p.position)
  - renderer.render()

### Deck
 - Deck() // fill list with cards and shuffle
 - drawCard() // pop stack (if empty: swap discarded & current cards, then shuffle)
 - discardCard()

## Data

```
enum CardKind =
  move1, move2, move3, turnRight, turnLeft, ...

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

class Tile =
  kind: TileKind
  subkind: int // 1..8 f.eks.
  position, direction: Vector2

class Deck =
  cards, discarded: ArrayList<CardKind>

class Player =
  number
  cards
  ip, port

class Robot =
  texture
  position
  registers
```

