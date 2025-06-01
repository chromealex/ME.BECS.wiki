ME.BECS has systems injections which may be useful in jobs or systems:

>[!IMPORTANT]
> If field is not public, it may cost some performance on system initialization because of reflection.
> Only jobs in methods will be affected by injections.

```csharp
public struct MySystem : ISystem {
    // This link will be injected automatically without reflection
    public InjectSystem<OtherSystem> system1;
    // This link will be injected too, but will cost some performance because of reflection
    public InjectSystem<OtherSystem> system2;

    public struct Job : ... {
        // This link will be injected automatically
        public InjectSystem<OtherSystem> system1;
        // This field will be injected too even if its a private
        private InjectSystem<OtherSystem> system2;
    }
}
```
