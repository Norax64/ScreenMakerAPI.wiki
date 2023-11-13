# ScreenMakerAPI

ScreenMakerAPI allows you to easily create custom screens with sprites for mods and pb scripts

## Getting started

```C#
// 1. Add "using ScreenMakerAPI;"
// 2. Create instance 
SceenMakerAPI Screen = new ScreenMakerAPI(surface); // surface is IMyTextSurface of the current screen
// 3. (optionnal) Draw grid on screen to help you 
Screen.ShowGrid();
// 4. Add content (text, image ...)
Screen.AddText("Hello Word !", new Vector2(0.5f, 0.5f), 1.0f, TextAlignment.CENTER, "Monospace", Color.White);
// 5. Update screen
Screen.Dispose();
```

***

### AddText

`AddText(text, pos, size, align, fontId, color1, color2, ratio)`

`string text` custom text

`Vector2 pos` position on screen (ratio between 0 to 1 or pixel)

`float size` text size

`string fontId` font Id

`TextAlignment align` alignment

`Color color1` Primary color

`Color color2` Secondary color

`float ratio` ratio between 0 to 1 to calc color with color1 and color2

```C#
AddText("Hello Word !", new Vector2(0.5f, 0.5f), 1.0f, TextAlignment.CENTER, "White", new Color(255, 0, 0), new Color(0, 255, 0), 0.5f);
```

### AddTexture

`AddTexture(sprite, pos, size, align, orient, color1, color2, ratio, preserveTextureRatio, testSprite)`

`string sprite` texture name

`Vector2 pos` position on screen (ratio between 0 to 1 or pixel)

`Vector2 size` size on screen (ratio between 0 to 1 or pixel)

`float orient` orientation in degre

`TextAlignment align` alignment

`Color color1` Primary color

`Color color2` Secondary color

`float ratio` ratio between 0 to 1 to calc color with color1 and color2

`bool preserveTextureRatio` true if screen width is greater than height

`bool testSprite` true if you want to raise an exception if the sprite does not exist

```C#
AddTexture("", new Vector2(0.5f, 0.5f), new Vector2(0.5f, 0.5f);
```

### AddFrame

`AddFrame(pos, size, align, color1, color2, ratio, background)`

`Vector2 pos` position on screen (ratio between 0 to 1 or pixel)

`Vector2 size` size on screen (ratio between 0 to 1 or pixel)

`TextAlignment align` alignment

`Color color1` Primary color

`Color color2` Secondary color

`float ratio` ratio between 0 to 1 to calc color with color1 and color2

`bool background` transparent background linked to the defined color

```C#
AddFrame(new Vector2(0.5f, 0.5f), new Vector2(0.5f, 0.5f), new Color(0, 100, 220), true);
```

### AddProgressBar

`AddProgressBar(pos, size, align, gradient, tiles color1, color2, ratio, bordercol, backcol)`

`Vector2 pos` position on screen (ratio between 0 to 1 or pixel)

`Vector2 size` size on screen (ratio between 0 to 1 or pixel)

`TextAlignment align` alignment

`bool gradient` false = simple colored bar, true = gradient color bar

`int tiles` number of tiles for gradient

`Color color1` Primary color

`Color color2` Secondary color

`float ratio` ratio between 0 to 1 to calc color with color1 and color2

`Color bordercol` add colored frame

`Color backcol` add colored background

```C#
AddProgressBar(new Vector2(0.5f, 0.5f), new Vector2(0.8f, 0.05f), new Color(255, 0, 0), new Color(0, 255, 0), 1.0f, bordercol: new Color(0, 100, 220));
```

### AddGraph

`AddGraphBar(pos, size, values, align, color1, bordercol)`

`Vector2 pos` position on screen (ratio between 0 to 1 or pixel)

`Vector2 size` size on screen (ratio between 0 to 1 or pixel)

`List<float> values` ratio list

`TextAlignment align` alignment

`Color color1` graph color

`Color bordercol` add colored frame

```C#
var RatioList = new List<float>() { 0.2f, 0.34f, 0.5f, 0.25f, 0.8f, 0.95f, 0.6f, 0.4f, 0.3f, 0.1f};
AddGraph(new Vector2(0.5f, 0.5f), new Vector2(0.6f, 0.3f), RatioList, Color.White, bordercol: new Color(0, 100, 220));
```
