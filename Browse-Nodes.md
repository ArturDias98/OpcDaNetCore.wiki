After create a [Opc Da Server instance](https://github.com/ArturDias98/OpcDaNetCore/wiki/Opc-Da-Server-actions) you can browse nodes available in the server.
## Browse the Root Node
```csharp
using var server = await new OpcDaFactory()
    .WithIp("localhost")
    .WithServerName("Kepware.KEPServerEX.V5")
    .BuildAsync();
var browse = await server.BrowseNodeAsync(null);
foreach (var browseElement in browse)
{
    Console.WriteLine($"{browseElement.Name}; {browseElement.Id}; Has children: {browseElement.HasChildren}");
}
```
## Browse a specific Node
```csharp
var browse = await server.BrowseNodeAsync(null);
var node = browse.FirstOrDefault()?.Id;
browse = await server.BrowseNodeAsync(node);
foreach (var browseElement in browse)
{
    Console.WriteLine($"{browseElement.Name}; {browseElement.Id}; Has children: {browseElement.HasChildren}");
}
```