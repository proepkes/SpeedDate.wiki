1. Clone this repository to your computer
1. Open "SpeedDate.sln" in Visual Studio
1. Set "SpeedDate.Server.Console" as your startup-project
1. Hit F5

The EchoPlugin provides a simple examples which echoes and incoming string back to the client. A simple usage of the EchoPlugin can be found in the class "TestEcho".

## Instantiate a server with configuration-file

    var server = new SpeedDateServer();
    server.Start(new FileConfigProvider("ServerConfig.xml")); 


## Instantiate a client with configuration-file

    var client = new SpeedDateClient();
    client.Started += () => { /* client connected, dome something */}; 
    client.Start("ClientConfig.xml");
 