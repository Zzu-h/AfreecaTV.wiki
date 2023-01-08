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