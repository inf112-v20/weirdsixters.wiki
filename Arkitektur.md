Forslag til arkitektur, skrevet i pseudo-kode.

```
class Board =
  grid: Tile[height][width]
  flags, belts, repairs: ArrayList<Tile>
  loadingBays: ArrayList<Vector2>

class Tile =
  kind: TileKind
  subkind: int // 1..8 f.eks.
  position, direction: Vector2

enum TileKind =
  empty, wall, hole, belt, flag, repair

enum CardKind =
  move1, move2, move3, turnRight, turnLeft, ...

class Deck =
  cards, discarded: ArrayList<CardKind>
```

## Game
fields:
- Deck
- Board

methods:
- networkEvent = players.add(ip, port)
- keyDown = players.local.move()
- render =
  - renderer.drawBoard()
  - for p in players: renderer.drawSprite(p.sprite, p.position)
  - renderer.render()

## Player
- number
- ip, port
- cards

## Robot
- sprite
- position
- registers

## Deck
 - Deck() // fill list with cards and shuffle
 - drawCard() // pop stack
 - discardCard() // swap discarded & current cards, then shuffle