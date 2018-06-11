### Build the server
1. Right-click on project "**SpeedDate.Server.Console**" and select "**Publish...**", then click the **Publish**-button

![Publish Server](https://i.imgur.com/qT6zIO8.png)

![Publish button](https://i.imgur.com/ADTC7J1.png)

2. Right-click on project "**SpeedDate.Client.Spawner.Console**" and select "**Publish...**", then click the **Publish**-button
3. Build project "**ConsoleGame**", this can be replaced by your own Game later on

![Build game](https://i.imgur.com/UUt0ouC.png)

4. Adjust the path to the game-executable inside "**SpawnerConfig.xml**"

![ExecutablePath](https://i.imgur.com/IE7YaHl.png)

5. Start a new **PowerShell**, cd to the repositories root folder. Step 1 should've created a new directory named "**Deploy\Server**". Start the server with the **dotnet**-command:

![Path](https://i.imgur.com/bdYFRFY.png)

![StartServer](https://i.imgur.com/Atd2opU.png)

6. Do the same for the **Spawner**:

![StartSpawner](https://i.imgur.com/C0XCR7m.png)

7. Inside Visual Studio, set "**SpeedDate.Client.Console.Example**" as StartUp Project & hit **run**:

![Fin](https://i.imgur.com/JwwPBtL.png)

The Client connects to the Master and starts a spawn-request. The Spawner will then spawn a new GameServer.