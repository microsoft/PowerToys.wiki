# Overview

Color Picker will let you easily and quickly pick any color from your screen and copy it into the clipboard. 

[Image of Color Picker next to Editor]

## Getting started

To start using Color Picker, you need to enable the utility in PowerToys settings (Color Picker section) first.
Once you have enabled it, you can choose one of these 3 behaviors, that will be executed by pressing the activation shortcut <kbd>Win</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> (note that this shortcut can be changed in the settings dialog)

[Image of settings page with activation behavior options]

* Opens Color Picker, after selecting a color, editor is opened and selected color is copied into the clipboard (in the default format - configurable in the settings dialog)
* Opens Editor directly, from here you can choose a color from a history, fine tune selected color or start picking a new color
* Opens Color Picker only and selected color will be copied into the clipboard

## Color Picker usage

After the Color Picker is activated, when you hover you mouse cursor over the color you would like to copy, press the left mouse button. If you want to see the area around your cursor in a more detail, scroll up to zoom in.
Copied color will be stored in your clipboard in the format that is configured in the settings (HEX by default)

[Gif of picking a color and zooming]

## Editor usage
Editor lets you see the history of picked colors (up to 20) and copy their representation in any predefined string format. You can configure what color formats and in a what order are visible in the editor. This configuration can be found in PowerToys settings.
[Gif of changing color formats in Settings]
Editor also allows you to fine tune any picked color or get a new similar color. Editor previews different shades of currently selected color - 2 lighter and 2 darker ones. 
[Image of editor with highlighted ColorPickerControl]
Clicking on any of those color shades will add this selection into the history of picked colors (appears on the top of the colors history list).
Color in the middle represents your currently selected color from the colors history. By clicking on it, the fine tuning configuration control will appear, that will let you change HUE or RGB values of the current color. Pressing _OK_ will add newly configured color into the colors history.   
[GIF with selecting  a middle color and changing values]

To remove any color from the colors history, right click a desired color and select _Remove_.

## Settings

Color picker will let you change following settings:
* Activation shortcut 
* Behavior of activation shortcut
* The format of a copied color (HEX or RGB)
* Order and appearance of color formats in the editor

[Image of settings]

## Limitations
* Color picker can't be displayed on top of start menu or action center (you can still pick a color)
* If currently focused application was started with an administrator elevation (_Run as administator_), the activation shortcut will not work, unless PowerToys were also started with an administator elevation.