## 이벤트 핸들러 바인딩

플로우에 공급되는 이벤트에 대해 의미 있는 처리를 하려면 각 플로우의 실행 컨텍스트 내에서 이벤트-핸들러 바인딩을 추가해야 합니다. x2clr은 대상 이벤트에 따라 정교하게 제어되는 핸들러들을 수시로 추가/제거할 것을 권장하지만, 다음과 같이 모든 이벤트를 수신해 타입 식별자에 따라 분기하는 전통적인 용법도 가능합니다.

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

허브에 이벤트를 포스팅할 때처럼, 다음과 같은 보다 간편한 용법을 위해 이벤트 확장 메소드가 제공됩니다.

```csharp
    new Event().Bind(OnEvnet);
```
