## Event Handler Binding

In order to do something meaningful upon the events that is fed to a flow, you need to add some event-handler bindings within the execution context of the flow. Although x2clr encourages frequent handler binding/unbinding on precisely configured target events, you can still rely on the old traditional approach with global event handler switching on event types.

```csharp
    ...
       Flow.Bind(new Event(), OnEvent);
    ...
    
    ...
    void OnEvent(Event e)
    {
        switch (e.GetTypeId())
        {
            case 1:
                // do something
                break;
            case 2:
                // do other thing
                break;
            ...
        }
    }
```

Just like the case of event posting, event extension methods are provided to support the following convenient usage.

```csharp
    new Event().Bind(OnEvnet);
```
