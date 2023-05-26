1. Activity 实现了 LifecycleOwner 接口，返回的是 LifecycleRegistry 对象。
2. LiveData 监听时调用 observe ，其实就是调用了 LifecycleRegistry 的 addObserver 方法传进去添加到要给 mObserverMap 里面
3. 生命周期监听是通过一个 ReportFragment 来进行的，这个Fragment 在 Activity onCreate 的时候被添加。
4. ReportFragment 里面生命周期回调都会调用一个 dispatch 方法，里面调用的是 LifecycleRegistry 的 handleLifecycleEvent，用来分发生命周期事件。
5. handleLifecycleEvent 里面将传进来的 Event 转换成 State，这个 State 是即将事件。
6. 然后调用 sync 方法同步事件。
7. sync 会判断当前状态是向前还是向后，然后调用 forwardPass 方法，里面从 mObserverMap 中获取元素 ObserverWithState，然后调用 ObserverWithState 的 dispatchEvent 方法分发事件
8. dispatchEvent 里面调用 LifecycleEventObserver（接口） 的 onStateChanged 方法
9. 