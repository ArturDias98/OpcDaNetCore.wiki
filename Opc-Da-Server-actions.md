# Opc Da Servers
## <h3 id="browse-server">Browse</h3>
You can find available servers using the ip address from the target machine.
```csharp
var servers = await BrowseOpcDaServers.BrowseServersAsync("localhost");
```
## Connect
You can connect to a server using the [selected server](#browse-server) or specifying the ip adress and server name.  
### Use Ip and Server name
```csharp
using var server = await new OpcDaFactory()
    .WithIp("localhost")
    .WithServerName("Kepware.KEPServerEX.V5")
    .BuildAsync();
```
### Use ServerHost
```csharp
var servers = await BrowseOpcDaServers.BrowseServersAsync("localhost");
var selctedServer = servers.FirstOrDefault();
using var server = await new OpcDaFactory()
    .WithServer(selctedServer)
    .BuildAsync();
```
> **_NOTE:_** The connection wil be stablished after build.