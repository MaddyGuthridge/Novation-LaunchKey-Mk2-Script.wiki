The `processorhelpers` module contains useful classes and functions for processing events.

# Class UiModeHandler

This class can be used to manage menu layers. You can use it if your processor has multiple menu modes that can be toggled and switched through. This function doesn't manage the implementation of those modes or control how the modes are switched between, so much of the implementation has been left up to the person using it.

## Constructor

Requires the parameter `num_modes` which is the number of different menus to be contained in the object.

To create a new ui mode handler with 5 modes, use the following code:
```py
ui_mode = processorhelpers.UiModeHandler(5)
```

## Next mode

To toggle to the next mode, use `UiModeHandler.nextMode()`.