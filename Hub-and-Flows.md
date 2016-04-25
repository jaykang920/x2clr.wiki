## Hub and Flows

Hub and flows are the core constructs that form the outline of x2clr applications, where x2clr event processing begins when the flows attached to the hub start up, and ends when those flows shut down. 

### Hub

Every x2clr process runs around a single hub. Since the `Hub` class is implemented as a singleton (accessable through the `.Instance` static property), you don't have to explicitly instantiate it. Regardless whether it is a dedicated application that fully relies on x2clr event processing or it is an existing application that lightly adopts x2clr, any x2clr program requires some common code that attaches flows to the hub, starts and stops them.

The following code snippet shows how to create two flow instances, attach them to the hub, and start/stop them.

```csharp
    Hub.Instance
        .Attach(new SingleThreadFlow())  // returns Hub instance for method call chaining
        .Attach(new MultiThreadFlow());

    Hub.Startup();  // start up attached flows

    // do something...

    Hub.Shutdown();  // shut down attached flows
```

If there is no need to separate the startup and shutdown parts, you can just take advantage of the `Hub.Flows` utility object to use a `using` block around it to automate shutdown call on block exit.

```csharp
    ...

    using (new Hub.Flows().Startup())  // start up attached flows
    {
        // do something...

        // attached flows are shut down implicitly on block exit
    }
```

### Flows

Concrete flows of x2clr inherit from one of the two abstract classes, `EventBasedFlow` and `FrameBasedFlow`, according to whether they wait for an event or they run periodic updates and check for any event to process, respectively.

One subclass of `FrameBasedFlow` is the `TimeFlow` class, which generates time-deferred or periodic events. We will look into the `TimeFlow` class in detail somewhere else.

x2clr provides the following three subtypes of `EventBasedFlow`, according to their threading models:

* `SingleThreadFlow` : Owns a single execution thread
* `MultiThreadFlow` : Owns multiple execution threads
* `ThreadlessFlow` : No own execution thread. Mainly used to embed x2clr into an application which demands that the logic processing must occur in its main thread (like a GUI program or a game client).

You may use these builtin flow classes directly, or you may write your own flows that inherit from them. But you would better restrict your flow subclassing to the cases that you need some behaviors that are not supported by existing flows. Simply adding application logic, it is a better idea to configure `Cases` subclasses and add them to basic flows, than to extend existing flows.

### Case

Usually, writing your own application logic begins with subclassing the `Case` class and overriding the methods `Setup()` and `Teardown()` to define startup/cleanup routines, respectively.

```csharp
public class MyCase : Case
{
    protected override void Setup()
    {
        // Initialization code, especially initial event-handler binding
    }

    protected override void Teardown()
    {
        // Cleanup code, except event-handler unbinding, if required
    }
}
```

Once you got the cases you need, you can add them to any flow attached to the hub.

```csharp
    Hub.Instance
        .Attach(new SingleThreadFlow()
            .Add(new MyCase())  // returns Flow instance for method call chaining
            .Add(new OtherCase()))
        .Attach(new MultiThreadFlow());

    ...
```