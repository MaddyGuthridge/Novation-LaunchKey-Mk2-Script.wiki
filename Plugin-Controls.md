This Script has the capability to handle events differently when certain Plugins or Windows are active. This can allow extremely fine-grained control over many unique plugins. Note that most of these controls are triggered only when InControl mode is disabled for affected hardware inputs, usually, this is managed automatically, but you can trigger it manually if required. Note that these controls can still be accessed by disabling InControl mode even if the plugin window isn't in the foreground (you can move back to the playlist or channel rack and these will still be processed).

See also: [FL Window Controls](https://github.com/MiguelGuthridge/Novation-LaunchKey-Mk2-Script/wiki/FL-Window-Controls)

# IMPORTANT NOTE

This functionality is extremely unreliable due to limitations in FL Studio's scripting API. Currently, it relies on using the name of the active window, rather than the name of the plugin driving the active window, which means that if you rename a plugin, the functionality will break. 

Fortunately, Image-Line is adding this functionality to FL Studio 20.7.2, so when that update arrives, I will release an update for this script adding support for it.

# Built-In Plugin Handlers

 - [FPC (Fruity Pad Controller)](https://github.com/MiguelGuthridge/Novation-LaunchKey-Mk2-Script/wiki/FPC-Plugin-Handler)
 - [Slicex, Fruity Slicer](https://github.com/MiguelGuthridge/Novation-LaunchKey-Mk2-Script/wiki/Slicex-Fruity-Slicer)
 - [Spitfire BBC Symphony Orchestra](https://github.com/MiguelGuthridge/Novation-LaunchKey-Mk2-Script/wiki/Spitfire-Audio-BBC-Symphony-Orchestra)

# Writing Custom Plugin Handlers for your own Plugins

See the [development reference](https://github.com/MiguelGuthridge/Novation-LaunchKey-Mk2-Script/wiki/Development-Reference)