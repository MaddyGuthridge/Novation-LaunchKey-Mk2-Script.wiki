This page provides an overview of the methods available to manipulate the lights on the controller.

# Module: `lightingconsts`

This object allows for access to various constants used for lighting. Use it to get colours, and lists of colours, and lighting modes.

## Getting a colour

Use the object `colours` to retrieve a colour based on its name. Note that colour names are referred to in all capitals.

The full list of colours is found in `lightingconsts.py` at approximately line 120.

Example usage:

```py
# Stores the colour red in the variable colour
colour = lightingconsts.colours["RED"]
```

```py
# Stores the colour lilac into the variable another_colour
another_colour = lightingconsts.colours["LILAC"]
```

## Getting a preset colour

Some functions should be associated with specific colours, and thus have constants associated with them. When possible, use these constants.

The full list of preset colours is available in `lightingconsts.py` at approximately line 177.

Example usage:

```py
# Stores the colour representing the pencil tool into the variable colour
colour = lightingconsts.TOOL_PENCIL
```

```py
# Stores the colour representing vertical navigation into the variable another_colour
another_colour = lightingconsts.UI_NAV_VERTICAL
```

## Getting a set of shades of a colour

A selection of colour sets is available. They contain various colours in a particular shade. Later elements in these lists are darker than earlier ones.

Note that only a small number of these are available. If possible, it'd be great if you could add some more.

The full list of colour shade sets is available in lightingconsts.py at approximately line 172.

Example usage:

```py
# Gets a list of blue colours and stores different shades into different variables.
shady_variable = lightingconsts.BLUE_SHADES
colour_1 = shady_variable[0] # Very light blue
colour_2 = shady_variable[4] # Dark blue
colour_3 = shady_variable[2] # Medium blue
```

## Getting a colour from an RGB value

Using `lightingconsts.colours.getClosestInt()` with an rgb value, returns the colour value for the closest available lighting colour.

# Object: `LightMap`

This object contains information and functions for manipulating the lights on the controller. It is passed to `redraw()` function in event processor modules.

## `LightMap.setPadColour()`: Set the colour of a drum pad.

Arguments:
 - x (int): The x coordinate of the drum pad.
 - y (int): The y coordinate of the drum pad.
 - colour: The colour (gathered using functions in `lightingconsts`
 - state: The lighting mode (see examples). Defaults to normal (`lightingconsts.MODE_ON`). Can be:
     - MODE_ON: Normal
     - MODE_OFF: Off
     - MODE_PULSE: Pulsing
     - Negative colour: Flashing with the that colour.
 - override (bool): Whether to override the current lighting colour and mode. Defaults to False. Don't use this unless you have to.

Example usage:

```py
# Set the top left drum pad to the colour orange.
lights.setPadColour(0, 0, lightingconsts.colous["ORANGE"])
```

```py
# Set the bottom right drum pad to the colour teal and pulsing.
lights.setPadColour(7, 1, lightingconsts.colous["TEAL"], lightingconsts.MODE_PULSE)
```

```py
# Set the 5th top drum pad to flash between pink and blue.
lights.setPadColour(4, 0, lightingconsts.colous["PINK"], -lightingconsts.colours["BLUE"])
```