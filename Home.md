# ScreenMakerAPI

ScreenMakerAPI allows you to easily create custom screens with sprites for mods and pb scripts

## Possibilities
  * Add text
  * Add image
  * Add frame
  * Add progress bar
  * Add graph

## Getting started

1. Create SceenMakerAPI Screen = new ScreenMakerAPI(surface) // surface is IMyTextSurface of the current screen
2. Use Screen.ShowGrid() to draw grid on screen for help you
3. Add content (text, image ...)
4. Update screen with Screen.Dispose()