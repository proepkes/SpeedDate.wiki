To run SpeedDate on multiple platforms, .NET Core SDK has to be installed:

1. Follow these [instructions](https://www.microsoft.com/net/download/linux-package-manager/ubuntu18-04/sdk-current)
1. To disable Microsoft spyware (optional): `export DOTNET_CLI_TELEMETRY_OPTOUT=1`
1. `cd` to Server
1. `dotnet SpeedDate.Server.Console.dll`
1. Congratulations, you are now running the fully-featured SpeedDate Masterserver on DigitalOcean (or any other VPS)