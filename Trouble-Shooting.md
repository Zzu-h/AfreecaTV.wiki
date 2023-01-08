# Trouble Shooting

## BroadPagingSource의 위치
- PagingSource를 보고 Data와 domain Module 중 어디에 위치하는 것이 옳은 일인가를 고민했다.
- PagingSource은 다음 페이지를 로드하고 이를 관리해주는 추상화된 계층으로 볼 수 있다.
- 즉, UI와 Data 계층 간에 추상화된 계층으로 Domain Layer에 더 적합다고 생각이 들어 이를 위치했다.
- ![참고](https://developer.android.com/static/codelabs/android-paging-basics/img/566d0f6506f39480_856.jpeg)

## Jetpack Navigation / Fragment Transaction
- android jetpack navigation을 활용하게 되면 이전 상태의 fragment를 저장할 수 없다.
  - 그래서 navigation을 포기하고 직접 Transaction 관리를 수행한다.

## WebView
- WebView를 통해 player를 요청해 받아오면 모바일 버전으로 화면을 띄우게 된다.
- 하지만 afreecatv의 player api는 player에 포커스가 안잡혀있으면 영상플레이가 멈추게 된다.
- 이를 해결하기 위해 모바일 버전이 아닌 웹버전으로 띄울 필요가 있었고, 다음의 코드를 통해 이를 해결했다.
- code
    ```kotlin
    with(settings) {
        javaScriptEnabled = true
        javaScriptCanOpenWindowsAutomatically = true
        domStorageEnabled = true
        useWideViewPort = false
        userAgentString = "Web"
    }
    ```

## Repository 구현체의 위치
- 지금까지 Repository 추상 클래스는 Domain Layer에 담아두고 구현체는 Data Layer에 담았다.
- 그 이유는 View와 Data Layer의 상호작용을 Repository를 통해 매핑이라던지 하나의 추상화를 거쳐가 서로의 분리를 더 명확히 했기 때문이다.
- Multi Module로 구현을 하게 되면서 Domain Module과 Data Module의 분리가 되며 구현체와 추상체가 서로 떨어지게 되었다.
- 하지만 모듈간의 의존을 하게 되면서 순환 의존이되어 문제가 발생했고, 구현체와 추상체가 하나로 묶여서 관리될 필요가 있었다.
- 그렇게 되었을 때, domain layer와 data layer에서 어디에 Repository를 담아야 할까를 고민하게 되었다.
- 나의 Repository의 역할은 data layer와 ui layer의 상호작용을 도맡는다.
- 그렇기에 Domain Layer에서 이 둘 사이의 상호작용을 하는 것이 옳다고 생각해 Domain Module에 담았다.