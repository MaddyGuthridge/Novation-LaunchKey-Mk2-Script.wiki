When writing a plugin processor, there are some required variables and functions that need to be included in order for the processor to able to function.

# `PLUGINS`

This is the list of plugins that the processor can handle. For example, if my processor could handle events for the plugin Soundgoodizer, I would write `PLUGINS = ["Soundgoodizer"]`. You can include as many plugins as you like in this list.

## Getting the active plugin name

If you need to determine between different plugins, you can use `internal.window.active_plugin`. For example:
```py
if internal.window.active_plugin == "Soundgoodizer":
    # Do soundgoodizer stuff
    pass
elif internal.window.active_plugin == "Sausage Fattener":
    # Do sausage fattener stuff
    pass
```

# `process()`

This function processes events when a plugin in the `PLUGINS` list is active. It receives a ParsedEvent as a parameter. You should do all of your processing of events in this function, or in subfunctions called by it.