Forslag til arkitektur, skrevet i pseudo-kode.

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

## Renderer
- constructor(boardSize)
- render =
  - drawBoard()
  - spriteBatch.render()
- drawBoard = orthogonalTiledMapRenderer.render()
- drawPlayer = drawSprite()
- drawSprite = spriteBatch.drawSprite()

## Player
- number
- ip, port
- cards

## Robot
- sprite
- position
- registers

## Deck
 - Deck()
 - drawCard()
 - discardCard()

## class Board =
  grid: Tile[height][width]
  flags, belts, repairs: ArrayList<Tile>
  loadingBays: ArrayList<Vector2>

## class Tile =
  kind: TileKind
  subkind: int // 1..8 f.eks.
  position, direction: Vector2

## enum TileKind =
  empty, wall, hole, belt, flag, repair