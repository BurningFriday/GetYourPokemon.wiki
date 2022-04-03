`IN PROGRESS`
<br/>

# 1. LiveData 내부 캐싱 관련.

LiveData를 Observe하고있던 Observer는 inactive되었다가 다시 active되면서 observe 시작.

LiveData는 observe할때 항상 마지막 값을 emit하므로 의도하지 않은 이벤트 처리가 수행될 수 있다.

그래서 이벤트를 1번만 emit하고 consume시키는 EventWrapper 개념을 만들어서 LiveData와 함께 사용.

```kotlin
/**
 * Used as a wrapper for data that is exposed via a LiveData that represents an event.
 */
open class Event<out T>(private val content: T) {

    var hasBeenHandled = false
        private set // Allow external read but not write

    /**
     * Returns the content and prevents its use again.
     */
    fun getContentIfNotHandled(): T? {
        return if (hasBeenHandled) {
            null
        } else {
            hasBeenHandled = true
            content
        }
    }

    /**
     * Returns the content, even if it's already been handled.
     */
    fun peekContent(): T = content
}
```

참고) 안드로이드 기술 블로그 :
https://medium.com/androiddevelopers/livedata-with-snackbar-navigation-and-other-events-the-singleliveevent-case-ac2622673150

<br/><br/>

# 2. 클린 아키텍처 관련.

![image](https://user-images.githubusercontent.com/6938292/161417391-bc29b42e-efbc-4969-9886-e68d1a3dd8dd.png)

_**"Don’t let ViewModels (and Presenters) know about Android framework classes"**_

LiveData > SharedFlow 로 개선하자.

참고) 안드로이드 기술 블로그 :
https://medium.com/androiddevelopers/viewmodels-and-livedata-patterns-antipatterns-21efaef74a54



