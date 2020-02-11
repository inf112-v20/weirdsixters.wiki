Forslag til arkitektur, skrevet i pseudo-kode.

## Game
- render = renderer.render()
- keyDown

## Renderer
- constructor(boardSize)
- render =
  - drawBoard()
  - spriteBatch.render()
- drawBoard = orthogonalTiledMapRenderer.render()
- drawPlayer = drawSprite()
- drawSprite = spriteBatch.drawSprite()