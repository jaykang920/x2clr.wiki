## 타임 플로우와 하트비트 이벤트

### TimeFlow

`TimeFlow`는 시간 지연된 이벤트 또는 반복적으로 발생하는 이벤트 들을 응용 프로그램 이벤트 허브에 포스팅하기 위해 사용되는 유틸리티 플로우입니다. `TimeFlow.Default` 정적 속성으로 기본 타임 플로우의 싱글턴 인스턴스를 얻어 사용할 수 있습니다.

#### 시간 지연된 이벤트 포스팅 예약하기

간단히 지금으로부터 몇 초 후에 이벤트가 포스팅 되기를 원한다면 다음과 같이 예약할 수 있습니다.

```csharp
    TimeFlow.Default.Reserve(new MyEvent(), 10.0);  // 10초 후에 MyEvent 예약
```

같은 작업을 위해 `TimeSpan` 구조체를 사용할 수도 있습니다.

```csharp
    TimeFlow.Default.Reserve(new MyEvent(), new TimeSpan(0, 0, 10));  // 10초 후에 MyEvent 예약
```

예약할 시간이 지금으로부터의 상대 시간이 아니라 절대 시간이라면 다음과 같이 `DateTime` 구조체를 사용하는 예약 함수들을 사용할 수 있습니다.

```csharp
    TimeFlow.Default.ReserveAtLocalTime(new MyEvent(), DateTime.Now + 1);

    TimeFlow.Default.ReserveAtUniversalTime(new MyEvent(), DateTime.UtcNow + 1);
```