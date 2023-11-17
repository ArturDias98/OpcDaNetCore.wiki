After create a [Opc Da Server instance](https://github.com/ArturDias98/OpcDaNetCore/wiki/Opc-Da-Server-actions) you can read and write available tags in the server.

<h1 id="read">Read</h1>

You can read items from a specific group or any item available in the server, but in all cases you must specify an existing group.
## Read all items from a group
```csharp
using var server = await new OpcDaFactory()
    .WithIp("localhost")
    .WithServerName("Kepware.KEPServerEX.V5")
    .BuildAsync();

var read = server.Read("Group 1");

foreach (var readElement in read)
{
    Console.WriteLine($"{readElement.ItemName} - {readElement.Value}");
}
```
## Read any item
**Group 1** is a existing group created [here](https://github.com/ArturDias98/OpcDaNetCore/wiki/Group-and-Subscription). Specifying a valid group, you can read any tag available in the server, not just the ones registred in the group.
```csharp
var readAny = server.Read("Group 1", "Simulation Examples.Functions.Ramp1", "Simulation Examples.Functions.Sine1");

foreach (var readElement in readAny)
{
    Console.WriteLine($"{readElement.ItemName} - {readElement.Value}");
}
```
<h1 id="write">Write</h1>

You can write values specifying a valid group, the tag name and the value. Specifying a valid group, you can write into any tag available in the server, not just the ones registred in the group.

```csharp
var valueToWrite1 = new ItemDataValue("Channel1.Device1.Tag2", 125);
var valueToWrite2 = new ItemDataValue("Channel1.Device1.Tag3", 126);
server.Write("Group 1",valueToWrite1, valueToWrite2);
```