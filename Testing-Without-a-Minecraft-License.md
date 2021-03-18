Having a paid copy of Minecraft isn't necessarily a prerequisite to Minecraft server plugin development. The Minecraft server software is always free, and some mod toolchains (such as Fabric and Forge) have a debug copy of Minecraft that works without a paid license.

These instructions use Fabric's mod development toolchain because I am familiar with it and their sample mod is much more accessible than Forge's. Using Forge instead works in exactly the same way, besides getting a working mod project. It doesn't matter which you use because we're not touching Fabric/Forge for this project (yet), this is just a method to get a Minecraft client running for testing.

If you use this method of playing Minecraft, you'll need to [enable offline mode](Offline-Server-Mode) on your server before your client can connect.

## Instructions
This is going to be separate from the plugin code, so make sure your terminal is not in a Git repository. I'd recommend starting out in the parent folder of the local plugin repository.

First, grab a copy of the Fabric example mod:
```bash
git clone https://github.com/FabricMC/fabric-example-mod.git
# Or if you're using SSH
# git clone git@github.com:FabricMC/fabric-example-mod.git
```

You might want to rename the `fabric-example-mod` directory to something like `minecraft-client` to avoid confusion about what you're using it for.

Open a terminal window and enter the `fabric-example-mod` directory (or whatever you renamed it to):
```bash
cd fabric-example-mod # or whatever you renamed it to
```

On Windows:
```shell
.\gradlew.bat runClient
```

On macOS/Linux:
```shell
./gradlew runClient
```

The first run will take a while as Gradle (a build automation tool) downloads and patches Minecraft. Subsequent launches will be faster.

And that's it! Every time you want to launch a Minecraft client, just run the same Gradle task from the mod directory. You can even open a new terminal window and run the task again to get multiple test clients:
![Three Minecraft clients connected to the same server, all running on the same computer](https://cdn.discordapp.com/attachments/816017203999539291/817182526854266890/unknown.png)

## Customize username
By default, the test client uses a random username. That doesn't help much when you're testing a mod that stores data specific to individual players. You can set a default username by adding this to the `build.gradle` file inside the test client directory:
```groovy
runClient {
    args '--username', 'yournamehere'
}
```

If you're running multiple clients connected to the same server, you'll need a different username for each client. You can set a specific username when you launch a new test client by adding it as a command-line argument:
```bash
./gradlew runClient --args="--username yournamehere"
```
**Note:** You have to add the argument in that weird nested way shown above. This is because the `--args` argument supplies arguments for the Minecraft client, which are handed to it by the Gradle task.