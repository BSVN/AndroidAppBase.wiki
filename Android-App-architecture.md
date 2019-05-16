The most important thing to focus on when starting to build a new app is architecture. The biggest mistake you can make is to go with no architecture style at all.

The topic of architecture choice has been quite controversial for the Android community in recent years. Even Google decided to get involved. In 2017 they proposed their own approach of standardized architecture by releasing Android Architecture Components. It was intended to make developers’ lives easier.

## Why should you care about app architecture?
Usually when you start working with Android you end up writing most of the core business logic in activities or fragments. This happens to all new Android developers, including myself. All short tutorials and all samples suggest doing that. And actually, for small apps created for explanation, that works good enough.

However, try to do that on a real app which is constantly changing according to the users’ needs and expanding it with new features. Soon you will see that your coding experience is getting more and more painful. Everything becomes managed by so-called “God Classes” like activities or fragments. These have so many lines of code that you get lost easily.

Basically all your code starts to look like spaghetti where everything is mixed up. All the parts depend on each other. Then when new changes are required by the business, you are left with no choice but to rebuild the entire project. Also that’s the point where architecture questions start to appear.

## Is there a better way to structure your code?
Of course there is! The key for high quality code is to follow the SOLID principles. I talked about this in my previous post (not without a reason). You should also apply some architecture pattern for separation of concerns. In fact, separation of concerns should be your ultimate goal. It is the most significant point which indicates code quality. There are quite a few patterns out there for app architectures. The most well known are the classic three tier architectures such as:

* MVC: Model-View-Controller
* MVP: Model-View-Presenter
* MVVM: Model-View-ViewModel

All these patterns represent the main similar idea — to structure your project’s code in a way that it is separated by the different generic layers. Every layer has its own responsibility. That’s why your project becomes modular: separated code parts are more testable, and your app is flexible enough for continuous changes.

If we talk about each pattern individually, the topic becomes too broad. I am only going to introduce you to each one just so you can understand main differences.

## The Model-View-Controller (MVC) pattern
This pattern was the first iteration Android app architecture took back in the old times. It suggests that you separate your code to 3 different layers:

Model — the data layer. Responsible for handling the business logic and communication with the network and database layers.

View — the user interface (UI) layer. It’s a simple visualization of the data from the Model.

Controller — the logic layer, gets notified of the user behavior and updates the Model as needed.
![MVC](https://cdn-images-1.medium.com/max/2400/0*DU4N6tj30K-cdILm.png)
This is the MVC schema. In it we can see that both the Controller and the View depend on the Model. The Controller updates the data. The View gets the data. However, the Model is separated and could be tested independently of the UI.

There are a few approaches of how to apply the MVC pattern. It’s quite confusing.

One is when activities and fragments act like the Controller. They are in charge of processing the data and updating the views. The problem with this architecture approach is that activities and fragments can become quite large and very difficult to test.

Another approach which seems more logical (and correct) is where activities and fragments should be the Views in the MVC world. The Controllers should be separate classes that don’t extend or use any Android class. Same for the Models.

Anyway if you investigate more about MVC, you will find out that when applied to an Android project, even in the correct way the code layers depend on each other. That’s why I would not recommend that you use it anymore for your next Android app.

## The Model-View-Presenter (MVP) pattern
After the first approach, which didn’t work, Android developers moved on and tried to use one of the most popular architectural patterns — MVP. This pattern represents a second iteration of architecture choice. This pattern became widely used and is still a recommended one. For anybody who starts Android development, it is easy to learn. Let’s have a look at its 3 separate layers roles:

Model — the data layer, which is the same as on MVC pattern. Responsible for handling the business logic and communication with the network and database layers.

View — the user interface (UI) layer. Displays the data and notifies the Presenter about user actions.

Presenter — retrieves the data from the Model, applies the UI logic and manages the state of the View, decides what to display, and reacts to user input notifications from the View. This is essentially the controller from MVC except that it is not at all tied to the View, just an interface.
![MVP](https://cdn-images-1.medium.com/max/2400/0*-FvjLCU4hd5O1mjn.png)
MVP schema shows that the View and the Presenter are closely related. They need to have a reference to one another. Their relationship is defined in a `Contract` interface class.

This pattern has one significant but controllable disadvantage. The Presenter tends to expand to a huge all-knowing class if you are not careful enough and don’t break your code according to single responsibility principle. However, generally speaking, the MVP pattern offers a very good separation of concerns. It could be your main choice for your project.

## The Model-View-ViewModel (MVVM) pattern
MVVM pattern is the third iteration of the approach. It became the architecture pattern recommended by Android team with Android Architecture Components’ release. As before, let’s take a look at its separate code layers:

Model — abstracts the data source. The ViewModel works with the Model to get and save the data.

View — that informs the ViewModel about the users’ actions.

ViewModel — exposes streams of data relevant to the View.

The difference compared to MVP pattern is that, in MVVM, the ViewModel does not hold a reference to the View as it is with the Presenter. In MVVM, the ViewModel exposes a stream of events to which various Views can bind. On the other hand, in the MVP case, the Presenter directly tells the View what to display. Let’s take a look at the MVVM schema:
![MVVM](https://cdn-images-1.medium.com/max/2400/0*wgul-7f3_G5PcN8T.png)
In MVVM the View has a reference to ViewModel. ViewModel has no information about the View. There is a many-to-one relationship between View and ViewModel.

## Comparison of MVC vs MVP vs MVVM
Here is a table which sums up all the patterns I talked about:
![Comp](https://cdn-images-1.medium.com/max/2400/0*IOIlEBcHQcJrTUks.png)

As you may have noticed, MVC is not so good compared to MVP and MVVM when building a modular and testable modern app. But each pattern has its own advantages and disadvantages. It is a good choice if it exactly fits your needs. I suggest that you investigate and learn more about all these patterns as it is worth it.