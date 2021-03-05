If you're [testing without a Minecraft license](Testing-Without-a-Minecraft-License), you won't be able to connect to most Minecraft servers, including local development servers. To allow connecting to your local server, in the folder where you keep your `craftbukkit-1.xx.jar` or `spigot-1.xx.jar` edit the `server.properties` file so that:

```properties
online-mode=false
```

## Explanation
`online-mode` doesn't control whether the server is online or not, it controls whether the server uses official Minecraft authentication servers or handles its own authentication "offline". Servers that are "offline" are also known as "cracked" servers. This isn't because they're modified or unofficial versions of the (always free) Minecraft server JAR, but because "cracked" Minecraft clients can connect to them.

## Player Skins

Since the server doesn't talk to Minecraft's authentication servers, it doesn't know about player skins and assigns everyone one of two default skins. When you're running multiple test clients, it can be hard to tell these players apart when they all have the same skin.

A plugin that can help with this is [SkinsRestorer](https://www.spigotmc.org/resources/skinsrestorer.2124/), which adds server commands to change out skins. All you need to do is drop its plugin JAR into the `plugins` directory of your server.

You can set your skin by running `skin set your_name skin_name` in the server console (or `/skin set your_name skin_name` in the game console if you gave your player op permissions). `skin_name` is the username of a player that has the skin you want. You can browse skins and players at [NameMC](https://namemc.com/).