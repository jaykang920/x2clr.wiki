## 이벤트 핸들러 바인딩

x2clr에서 각각의 플로우는 자신만의 이벤트-핸들러 바인딩 맵을 관리합니다. 플로우에 공급되는 이벤트에 대해 의미 있는 처리를 하려면 각 플로우의 실행 컨텍스트 내에서 이벤트-핸들러 바인딩을 추가해야 합니다. x2clr은 대상 이벤트에 따라 정교하게 제어되는 핸들러들을 수시로 추가/제거할 것을 권장하지만, 다음과 같이 모든 이벤트를 수신해 타입 식별자에 따라 분기하는 전통적인 용법도 가능합니다.

```csharp
   Flow.Bind(new Event(), OnEvent);
```
```csharp    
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

`Flow` 클래스는 현재 스레드를 실행 중인 플로우를 식별할 수 있는 `CurrentFlow`라는 스레드 로컬 속성을 갖고 있습니다. 우리가 현재 플로우에 바인딩을 추가하기 위해 단순히 `Flow.Bind()` 정적 메소드를 사용할 수 있는 것은 이 때문입니다.

이미 등록된 바인딩을 제거하기 위해서는 단순히 `Bind` 대신 `Unbind` 메소드를 사용하면 됩니다.

```csharp
    Flow.Unbind(new Event(), OnEvent);  // or new Event().Unbind(OnEvnet);
```
