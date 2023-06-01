To create the new world you can use this API:

```csharp
var world = World.Create();
...
world.Dispose();
```

Using custom properties:
```csharp
var world = World.Create(WorldProperties.Default);
...
world.Dispose();
```

Using byte array:
```csharp
var world = World.Create(bytesArr);
...
world.Dispose();
```

You can create temporary worlds:
```csharp
using var world = World.Create();
...
```
