1. Make a new directory to hold your server (make sure it isn't a subdirectory of the plugin repository or any Git repository)
1. Download [Spigot-1.16.5.jar](https://getbukkit.org/download/spigot) into this folder
1. Run the server JAR file once to generate a bunch of files
1. Edit the `eula.txt` file so that `eula=true`
1. Download [SkinRestorer 14](https://ci.codemc.io/job/SkinsRestorer/job/SkinsRestorerX/lastSuccessfulBuild/artifact/target/SkinsRestorer.jar) and copy it into the `plugins` folder
1. Copy the `plugins` folder from the minecraft_rp_mod repository into the root folder of your server directory (to preserve folder structure) to copy the necessary skins into your server
1. Run the server JAR file to start the server

Clients can connect to your running server by connecting to `localhost` as the IP address.