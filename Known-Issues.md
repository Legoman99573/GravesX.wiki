# Known Issues
> [!WARNING]  
> These plugins have incompatibilities or overall breaks Graves/GravesX

## Graves 4.9 by Ranull
### java.lang.NoSuchMethodError: 'java.lang.String com.mojang.authlib.properties.Property.getValue()'
Graves 4.9 stopped working as of 1.20.4 when authlib removed old deprecated methods. The only solution is to run GravesX or other forks that patch this issue. Graves by Ranull was last updated August 15, 2022.

## PlayerNPC Plugin Integration/support
### My player corpses aren't working correct as of 1.20+
After some serious attempts to get PlayerNPC working again for 1.20+ versions of graves it currently seems that without PlayerNPC's updating their plugin there is no further support that can be given for the PlayerNPC integration of Graves. As soon as an update comes out for PlayerNPC's a new fix can be attempted. Either disable the integration and use one of the many other versions of grave creation or stay on an edition of Minecraft/PlayerNPC prior to 1.20

## DeadlyDisaster Plugin integration/support
### After a disaster my hologram is permanently stuck!
The plugin DeadlyDisaster's current methods of handling entities destroys graves in a method that makes the hologram persistent. There is no work around. The developer of that plugin will need to implement an entity blacklist. If you end up with a busted hologram you will need to navigate to `spigot.yml` in your root directory and turning on ticking armor stands.

# Mohist and other hybrid Forge/Fabric style server JARs
## Graves is not working with "xyz" JAR.
Server JARs that incorporate mods and plugins are no longer supported. At some point in 1.20 they became unstable and are a use at your own risk now. There are plenty of wonderful Graves mods on Curseforge out there and we suggest running one of those instead at this time. 
> [!CAUTION]
> Please keep in mind that the plugin is developed for Spigot/Paper, Anything beyond that is just a happy coincidence that it works.

# Services with strict JAR requirements
## I use Aternos (Or other services that restrict which JAR's I can use)
[GravesX](https://aternos.org/addons/a/spigot/118271) is available on Aternos, which is free to use. Keep note that we recommend using an external database to save graves data if you planned to use as a production environment. Since files can't be uploaded to aternos and the SQLite Database or H2 database gets corrupted, you will have to delete the data folder and start fresh. This isn't an issue for friends only server as likely the server won't be used that often.

# ItemsAdder
## All I see is a floating stone block above a grave?
If writing is enabled in config, everything will be written to the ItemAdder folder. You will need to run `/iazip` and then follow your [hosting method](https://itemsadder.devs.beer/plugin-usage/resourcepack-hosting) to apply them.

# Database Generation
## I get errors in my console when setting up a database through H2 and SQLite.
Though we tried mitigating this, it's a given that errors will generate, but rest assured that it should be set up no problem. If the errors still occurs after a restart, then check your drive to make sure it's able to read/write properly. If it still occurs, switch to another database provider located in config.yml.

# Plugin Conflicts
## AdvancedEnchantments
Items like Soulbound can cause dupe bugs. To eliminate this, you will need to use lore-contains and include the SoulBound name in it. If you translate this, you will need to set to that translation.

## ClearLag++
This plugin will clear out inventory before a grave is created. They recommend using their paid plugin instead. If you need to optimize your server, check out https://github.com/YouHaveTrouble/minecraft-optimization on best practices.