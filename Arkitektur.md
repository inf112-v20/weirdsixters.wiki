Forslag til arkitektur, skrevet i pseudo-kode.

## Game
fields:
- deckOfCards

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

## Bot
- sprite
- position
- registers

## Statiske ting på banen
- vegg
- hull
- flagg
- tannhjul
- laser
- belter + express