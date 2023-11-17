- **Group**: A collection of Opc Da Tags (Items). Each tag are unique and can be monitored.
- **Subscription**: Are a collection of monitored tags. Each time you add a tag to a group, it will be monitored updating the actual state of the subscription.

# Create a Group
You must specify a unique name for the group, the update rate (how fast you want to be notify when the value of the tag changes) and the tags (Items)
```csharp
Group group1 = new("Group 1", 1000, new List<string> { "Channel1.Device1.Tag1", "Channel1.Device1.Tag2" });
Group group2 = new("Group 2", 1000, new List<string> { "Simulation Examples.Functions.Ramp1", "Simulation Examples.Functions.Sine1" });
```
## Register Group
### On create the instance
[see for more information](https://github.com/ArturDias98/OpcDaNetCore/wiki/Opc-Da-Server-actions)
```csharp
using var server = await new OpcDaFactory()
    .WithIp("localhost")
    .WithServerName("Kepware.KEPServerEX.V5")
    .WithGroup(group1, group2)
    .WithDataChangedCallback(PrintValues)
    .BuildAsync();

static void PrintValues(IEnumerable<ItemDataValue> items)
{
    foreach (var item in items)
    {
        Console.WriteLine($"{item.ItemName}: {item.Value}");
    }
}
```
### After create instance
In this case, if the group already exists (group with the same name), the items will be include in the current subscription
```csharp
using var server = await new OpcDaFactory()
    .WithIp("localhost")
    .WithServerName("Kepware.KEPServerEX.V5")
    .WithDataChangedCallback(PrintValues)
    .BuildAsync();
server.AddItems("Group 1", "Simulation Examples.Functions.Ramp2", "Simulation Examples.Functions.Ramp3");

static void PrintValues(IEnumerable<ItemDataValue> items)
{
    foreach (var item in items)
    {
        Console.WriteLine($"{item.ItemName}: {item.Value}");
    }
}
```
> OBS: Only distinct items will be include.

## Remove Group
```csharp
server.RemoveGroup("Group 1");
```
Remove items from group
```csharp
server.RemoveItems("Group 1", "Simulation Examples.Functions.Ramp2", "Simulation Examples.Functions.Ramp3");
```