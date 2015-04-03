We start with a very simple console application that replaces the lowercase letters of an input string with their uppercase counterparts.

```csharp
using System;

class HeadFirst0
{
    public static void Main()
    {
        while (true)
        {
            string message = Console.ReadLine();
            if (message == "quit")
            {
                break;
            }
            else
            {
                var result = message.ToUpper();
                Console.WriteLine(result);
            }
        }
    }
}
```

Yes, it's not so interesting. And getting it worse. we are told that this application should support separate-threaded capitalization and console output. Someone even say about client/server architecture service. Of course, we think it's crazy, but we decide to bring x2clr to meet the requirements.

## Preparing Shared Knowledge

We write an x2 definition XML file and name it `HeadFirst.xml`. We define two events there: one for capitalization request with input message, and the other for response with result string. Please note that we simply focus on how to communicate (messages), not how to do (actions), writing definitions in this example.

```xml
<?xml version="1.0" encoding="utf-8"?>
<x2>
    <event name="CapitalizeReq" id="1">
        <property name="Message" type="string"/>
    </event>
    <event name="CapitalizeResp" id="2">
        <property name="Result" type="string"/>
    </event>
</x2>
```

Running x2clr xpiler on it gives us the C# source file `HeadFirst.cs`, and we can bring it into our project. Now the two events, `CapitalizeReq` and `CapitalizeResp` are available as C# class types.

It's usually a good idea to build the shared knowledge as a separate class library so that it can be referenced from multiple projects.

## Partitioning Application Logic

Now we define actions that works on the above messages. We pick up two key tasks in the original application, and encapsulates them into respective x2 cases.

```csharp
public class CapitalizerCase : Case
{
    protected override void SetUp()
    {
        new CapitalizeReq().Bind(req => {
            new CapitalizeResp {
                Result = req.Message.ToUpper()
            }.InResponseOf(req).Post();
        });
    }
}
```

`CapitalizerCase` binds a delegate handler for every `CapitalizeReq` event. The handler creates a new `CapitalizeResp` event in response, fills its `Result` property with the capitalized result string, and posts it up to the hub.

```csharp
public class OutputCase : Case
{
    protected override void SetUp()
    {
        new CapitalizeResp().Bind(e => Console.WriteLine(e.Result));
    }
}
```

`OutputCase` binds a delegate handler for every `CapitalizeResp` event. The handler prints out the `Result` property of the response event.

Since x2 cases might run on any flow in any process, it is also a good idea to package them into a fine-grained set of class libraries for easy re-structuring.

## Going Multithreaded

We re-write the application in x2 way.

```csharp
using System;

using x2;
using x2.Flows;

class HeadFirst1
{
    public static void Main()
    {
        Hub.Instance
            .Attach(new SingleThreadedFlow()
                .Add(new CapitalizerCase())
                .Add(new OutputCase()));

        using (var flows = new Hub.Flows())
        {
            flows.StartUp();

            while (true)
            {
                string message = Console.ReadLine();
                if (message == "quit")
                {
                    break;
                }
                else
                {
                    new CapitalizeReq { Message = message }.Post();
                }
            }
        }
    }
}
```

This new application seems to work the same as the original one. But it effectively runs the capitalization and output tasks in a separate thread.

Once we have built up an x2 application structure, it's quite easy to reconfigure its threading model or distribution topology, without modifying the case logic. For example, the following trivial change will introduce another thread to separate the console output task from the capitalization task:

```csharp
    public static void Main()
    {
        Hub.Instance
            .Attach(new SingleThreadedFlow("CapitalizerFlow")
                .Add(new CapitalizerCase()))
            .Attach(new SingleThreadedFlow("OutputFlow")
                .Add(new OutputCase()));
        ...
```

## Going Client/Server

### Capitalizer Server

```csharp
using System;

using x2;
using x2.Flows;
using x2.Links.SocketLink;

class HeadFirst3Server
{
    class CapitalizerServer : AsyncTcpServer
    {
        public CapitalizerServer() : base("CapitalizerServer") { }

        protected override void SetUp()
        {
            base.SetUp();
            EventFactory.Register<CapitalizeReq>();
            new CapitalizeResp().Bind(Send);
            Listen(6789);
        }
    }

    public static void Main()
    {
        Hub.Instance
            .Attach(new SingleThreadedFlow()
                .Add(new CapitalizerCase())
                .Add(new CapitalizerServer()));

        using (var flows = new Hub.Flows())
        {
            flows.StartUp();

            while (true)
            {
                string message = Console.ReadLine();
                if (message == "quit")
                {
                    break;
                }
            }
        }
    }
}
```

### Capitalizer Client

```csharp
using System;

using x2;
using x2.Flows;
using x2.Links.SocketLink;

class HeadFirst3Client
{
    class CapitalizerClient : AsyncTcpClient
    {
        public CapitalizerClient() : base("CapitalizerClient") { }

        protected override void SetUp()
        {
            base.SetUp();
            EventFactory.Register<CapitalizeResp>();
            new CapitalizeReq().Bind(Send);
            Connect("127.0.0.1", 6789);
        }
    }

    public static void Main()
    {
        Hub.Instance
            .Attach(new SingleThreadedFlow()
                .Add(new OutputCase())
                .Add(new CapitalizerClient()));

        using (var flows = new Hub.Flows())
        {
            flows.StartUp();

            while (true)
            {
                string message = Console.ReadLine();
                if (message == "quit")
                {
                    break;
                }
                else
                {
                    new CapitalizeReq { Message = message }.Post();
                }
            }
        }
    }
}
```
