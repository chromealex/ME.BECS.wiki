```csharp
// Create new entity with current world context
var ent = Ent.New();
```

```csharp
// Create new entity in the world
var ent = Ent.New(in world);
```

```csharp
// Create new entity in the system
var ent = Ent.New(in systemContext);
```

```csharp
// Create new entity in the system with default config and name
var ent = Ent.New(entityConfig, systemContext, "EntityEditorName");
```

```csharp
// Create new entity by world id
var ent = Ent.New(worldId);
```

```csharp
// Destroy entity
ent.Destroy();
```

```csharp
// Get entity's version
// Returns number of API calls with may change entity's state (Get/Remove/Set) 
ent.Version;
```

```csharp
// Get entity's version group (use with ComponentGroup attribute)
// Returns number of API calls which may change entity's state (Get/Remove/Set) for components having this groupId
ent.GetVersion(groupId);
```

```csharp
// Clone entity
var clone = ent.Clone();
```

```csharp
// Clone entity with hierarchy
var clone = ent.Clone(true);
```

```csharp
// Copy entity
ent.CopyFrom(sourceEntity);
```

```csharp
// Get entity representation as ulong
ent.ToULong();
```

```csharp
// Find entity by ulong
new Ent(ulong);
```