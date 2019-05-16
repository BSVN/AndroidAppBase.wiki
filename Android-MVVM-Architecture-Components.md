If you’re familiar with the Android application lifecycle, you know what a headache it can be to build an app that avoids all data flow problems and persistence and stability issues which usually appear during configuration change.

In 2017, the Android team decided we’d struggled enough. They assumed responsibility and introduced the Android Architecture Components framework. This finally lets you solve all these issues without complicating your code or even applying hacks to it.

Android Architecture Components is a collection of libraries that helps you design robust, testable, and maintainable apps. At the current moment when I am writing this blog post, it consists of these components:

* [Data Binding](https://developer.android.com/topic/libraries/data-binding) — declaratively bind observable data to UI elements
* [Lifecycles](https://developer.android.com/topic/libraries/data-binding) — manage your activity and fragment lifecycles
* [LiveData](https://developer.android.com/topic/libraries/architecture/livedata) — notify views when underlying database changes
* [Navigation](https://developer.android.com/topic/libraries/architecture/navigation) — handle everything needed for in-app navigation
* [Paging](https://developer.android.com/topic/libraries/architecture/paging) — gradually load information on demand from your data source
* [Room](https://developer.android.com/topic/libraries/architecture/room) — fluent SQLite database access
* [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel) — manage UI-related data in a lifecycle-conscious way
* [WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager) — manage your Android background jobs

Here is an example of MVVM architecture pattern diagram in an app:
![MVVM Dia](https://cdn-images-1.medium.com/max/1600/1*0-hsCQF-Ry0cV2332YE3Aw.png)