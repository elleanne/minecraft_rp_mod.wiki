To build the mod, open a terminal window in the repository directory.

**Windows**
```powershell
.\gradlew.bat build
```

**macOS/Linux**

First, make the script executable (only need to do this once)
```bash
sudo chmod +x ./gradlew
```

Every time you want to build the plugin:
```bash
./gradlew build
```

The first run will take a while as Gradle downloads and sets itself up. Subsequent runs will be much faster.

The output plugin JAR is in `build/libs`. Copy this into the `plugins` folder of your Bukkit server to install/update the plugin.
