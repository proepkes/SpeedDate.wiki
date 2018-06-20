### Preface
SpeedDate looks for every class that implements the interface **IPlugin** in every dll-file that is inside the executing directory. That means: if you make a separate solution for your plugins, you have to copy the resulting dll-file into the SpeedDate-directory.

# Writing a custom Plugin

Plugins extend the functionality of the server. For every server-plugin there should exist a corresponding client-plugin to access the server-functionality. **It is good practice to place server- and client-plugins into separate projects.**

## Create a Server-Plugin

Create a new class that inherits from **SpeedDateServerPlugin**:

    class ExampleServerPlugin : SpeedDateServerPlugin
    {
    }

## Create a Client-Plugin

Create a new class that inherits from **SpeedDateClientPlugin**:

    class ExampleClientPlugin: SpeedDateClientPlugin
    {
    }

## Overwrite "Loaded"-method

ServerPlugins have access to the field **Server** and ClientPlugins have access to the field **Connection** to call several methods or to subscribe to events of your interest. Any fields that are injected by the [Inject]-attribute will not be initialized before **Loaded** was not called, so do **NOT** use them in the constructor. **It is good practice to avoid any constructor-logic for plugins.**

Example for a ServerPlugin:

    public override void Loaded(IPluginProvider pluginProvider)
    {
        Server.PeerConnected += ServerOnPeerConnected;
    }

### Reference to other plugins

If the plugin requires to call methods from other plugins (for example: AuthenticationPlugin requires methods from the DatabasePlugin), the Loaded-method passes an IPluginProvider which is able to resolve other plugins:

    public override void Loaded(IPluginProvider pluginProvider)
    {
        _database = pluginProvider.Get<MyDatabasePlugin>();
    }

## Custom configuration

To make the plugin configurable through the Xml-Configuration, add a new class that holds the configurable variables and implement the **IConfig**-interface:

    class MyServerPluginConfig : IConfig
    {
        public bool SettingWhatever { get; set; }
    }

Next, get your configuration inside the plugin by add the corresponding field and appy the [Inject]-attribute to it:

    [Inject] private MyServerPluginConfig _config;

To configure the plugin, add the corresponding tag inside the *.xml-configuration:

    <MyServerPluginConfig SettingWhatever="false"/>

You can also configure your plugins from within the code, see "SpeedDate.Client.Spawner.Console" for an example.

## Additional dependencies

If, for example, the plugin should write log-entries, simply add the following line to the plugin and SpeedDate will handle the rest for you:

    [Inject] private ILogger logger;

Please note that injected properties are initialized **after** the constructor.