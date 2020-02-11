Forslag til arkitektur, skrevet i pseudo-kode.

## Game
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

## Bot
- sprite
- position
- registers