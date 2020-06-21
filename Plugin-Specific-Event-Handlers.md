This Script has the capability to handle events differently when certain Plugins or Windows are active. This can allow extremely fine-grained control over many unique plugins.

# IMPORTANT NOTE

This functionality is extremely unreliable due to limitations in FL Studio's scripting API. Currently, it relies on using the name of the active window, rather than the name of the plugin driving the active window, which means that if you rename a plugin, the functionality will break. 

Make some noise on [this post](https://forum.image-line.com/viewtopic.php?f=1994&t=231408#p1505966) on Image-Line's forum to help get this functionality added as soon as possible.

# Built-In Plugin Handlers

 - [FPC (Fruity Pad Controller)](https://github.com/MiguelGuthridge/Novation-LaunchKey-Mk2-Script/wiki/FPC-Plugin-Handler)

# Writing Custom Plugin Handlers for your own Plugins

Due to the modularity of this system, writing your own handlers for plugins shouldn't be too challenging. I will add a Wiki page outlining this soon. 