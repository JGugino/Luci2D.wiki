# **Displaying Graphics**

Rendering graphics in Luci2D is done using the Java AWT Canvas and the built AWT Graphics2D object. However Luci2D does provide customized methods of the built Graphics2D methods to make rendering shapes, changing colors, changing fonts, etc simpler.

### Table of Contents
  - [Renderer](#renderer)
  - [ShapeRenderer](#shaperenderer)
  - [ImageRenderer](#imagerenderer)
  - [FontRenderer](#fontrenderer)

---

## Renderer

The `Renderer` class is the heart of all the rendering that happen inside of Luci2D, the `Renderer` also has some useful objects to make rendering a smoother experience. You can also access the built in AWT Graphics object from here by calling the `getGraphics()` method.

---

## ShapeRenderer

The `ShapeRender` is instantiated within the `Renderer` class, and can only be used through a reference of the `Renderer` class which is included inside the `render(GameManager _gm, Renderer _r)`, and `start(GameManager _gm, Renderer _r)` methods that get implemented with every instance of `Game`, `GameState`, `GameObject` classes. However if you need access to it outside of one those methods you can gain access to the instance of it from the GameManager.

|Method | Description     | Return |
|:---   |:---:            | :---: |
|[`drawFilledRect()`](#draw-filled-rect)| Renderers a filled rectangle to the `Canvas` based on arguments| `void` |
|[`drawFilledRoundedRect()`](#draw-filled-rounded-rect)| Renderers a filled rectangle with rounded corners to the `Canvas` based on arguments| `void` |
|[`drawFilledCircle()`](#draw-filled-circle)| Renderers a filled cricle to the `Canvas` based on arguments| `void` |

#### `drawFilledRect()` {#draw-filled-rect}

|Method | Arguments     |
|:---   |:---:            |
|`drawFilledRect(float, float, int, int)`| ( x, y, width, height) |
|`drawFilledRect(float, float, int, int, Color)`| (x, y, width, height, shapeColor)|
|`drawFilledRect(float, float, int, int, Color, Color)`| (x, y, width, height, shapeColor, borderColor) |

#### `drawFilledRoundedRect()` {#draw-filled-rounded-rect}

|Method | Arguments     |
|:---   |:---:            |
|`drawFilledRoundedRect(float, float, int, int, int, int)`| (x, y, width, height, arcWidth, arcHeight) |
|`drawFilledRoundedRect(float, float, int, int, int, int, Color)`| (x, y, width, height, arcWidth, arcHeight, shapeColor)|
|`drawFilledRoundedRect(float, float, int, int, int, int, Color, Color)`| (x, y, width, height, arcWidth, arcHeight, shapeColor, borderColor) |

#### `drawFilledCirlce()` {#draw-filled-circle}

|Method | Arguments     |
|:---   |:---:            |
|`drawFilledCirlce(float, float, int, int)`| (x, y, width, height) |
|`drawFilledCirlce(float, float, int, int, Color)`| (x, y, width, height, shapeColor)|
|`drawFilledCirlce(float, float, int, int, Color, Color)`| (x, y, width, height, shapeColor, borderColor) |

---

## ImageRenderer

Like the `ShapeRenderer`, the `ImageRenderer` is also instantiated within the `Renderer` class and need to be referenced through that object.

|Method | Description     | Return |
|:---   |:---:            | :---:  |
|[`drawImage()`](#draw-image)| Renderers a BufferedImage to the `Canvas` based on arguments.| `void`|
|[`getImageFromPath()`](#get-image-path)| Returns the `BufferedImage` found at the specified location.| `BufferedImage`|
|[`generateSpriteSheet()`](#generate-sprite-sheet)| Generates a `SpriteSheet` object based on defined arguments then adds it to a `HashMap<String, SpriteSheet>` called `generatedSpriteSheets`| `SpriteSheet`|

#### `drawImage()` {#draw-image}

|Method | Arguments     |
|:---   |:---:            |
|`drawImage(BufferedImage, float, float)`| (image, x, y) |
|`drawImage(BufferedImage, float, float, int, int)`| (image, x, y, width, height)|

#### `getImageFromPath()` {#get-image-path}

|Method | Arguments     |
|:---   |:---:            |
|`getImageFromPath(String)`| (path) |

#### `generateSpriteSheet()` {#generate-sprite-sheet}

|Method | Arguments     |
|:---   |:---:            |
|`generateSpriteSheet(String, BufferedImage, int, int,int ,int)`| (spriteSheetID, spriteSheetImage, totalColumns, totalRows, spriteWidth, spriteHeight) |
|`generateSpriteSheet(String, String, BufferedImage, int, int,int ,int)`| (spritePrefix, spriteSheetID, spriteSheetImage, totalColumns, totalRows, spriteWidth, spriteHeight)|

---

## FontRenderer

Like the `ShapeRenderer` and `ImageRenderer`, the `FontRenderer` is also instantiated within the `Renderer` class and need to be referenced through that object.

##### Static Variables
`public static final Font DEFAULT_FONT = new Font("Sans-Serif", Font.PLAIN, 18);`

|Method | Description     | Return |
|:---   |:---:            | :---:  |
|[`drawString()`](#draw-string)| Renderers a String to the `Canvas` based on arguments.| `void`|
|[`updateFont()`](#update-font)| Sets the current `Font` that is being used.| `void`|

#### `drawString()` {#draw-string}

|Method | Arguments     |
|:---   |:---:            |
|`drawString(String, float, float)`| (content, x, y) |
|`drawString(String, float, float, Color)`| (content, x, y, fontColor)|
|`drawString(String, float, float, Color, Font)`| (content, x, y, fontColor, font)|

#### `updateFont()` {#update-font}

|Method | Arguments     |
|:---   |:---:            |
|`generateSpriteSheet(Font)`| (font) |
