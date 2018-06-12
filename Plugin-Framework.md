This page is work in progress.

### Preface
SpeedDate looks for every class that implements the interface **IPlugin** in every dll-file that is inside the executing directory. That means: if you make a separate project for your plugins, you have to copy the resulting dll-file into the SpeedDate-directory.

# Writing your own Plugin

Plugins extend the functionality of the server. For every server-plugin there should exist a corresponding client-plugin to access the server-functionality. It is good practice to place server- and client-plugins into separate projects.

## Create a Server-Plugin

Create a new class that inherits from **SpeedDateServerPlugin**:

`
namespace SpeedDate.ServerPlugins
{
    class ExampleServerPlugin : SpeedDateServerPlugin
    {
    }
}
`

## Create a Client-Plugin

Create a new class that inherits from **SpeedDateClientPlugin**:

`
namespace SpeedDate.ClientPlugins
{
    class ExampleClientPlugin: SpeedDateClientPlugin
    {
    }
}
`

## Overwrite "Loaded"-method

ServerPlugins have access to the field **Server** and ClientPlugins have access to the field **Connection** to call several methods or subscribe to events of your interest. These fields are not inizialized before **Loaded** was not called, so do **NOT** use them in the constructor.

Example for a ServerPlugin:

public override void Loaded(IPluginProvider pluginProvider)
{
    Server.PeerConnected += ServerOnPeerConnected;
}

### Reference to other plugins

If your plugin requires to call methods from other plugins (for example: AuthenticationPlugin requires methods from the DatabasePlugin), the Loaded-method provides you with a IPluginProvider which resolves the Plugin for you:

public override void Loaded(IPluginProvider pluginProvider)
{
    `_database = pluginProvider.Get<MyDatabasePlugin>();`
}

## Custom configuration