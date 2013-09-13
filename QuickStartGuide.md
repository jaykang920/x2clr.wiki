### Capitalizer Sample

Let's start with the familiar hello world console application.

```csharp
using System;

class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("hello, world");
    }
}
```

For our example, we assume a trivial requirement that we should replace all the lowercase letters in the given string with their uppercase correspondents. We already know that String.ToUpper

```csharp
using System;

class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine(Capitalize("hello, world"));
    }

    static string Capitalize(string s)
    {
        return s.ToUpper();
    }
}
```

