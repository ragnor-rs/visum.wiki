This is documentation for Visum framework. See the contents to the right.

For more information on Visum sample app, please visit https://github.com/ragnor-rs/mvp-sandbox/wiki

#What's going on
Visum helps you build clean, testable and beautiful app.

##How Visum helps you?
Visum enforces you to build your application with MVP architecture. 
Visum helps you to organize inversion of control in very convenient and useful way.
For example you want loose your recyclerView items data on orientation change. Sounds interesting?
Get familiar with Visum!

#Getting familiar.
Let's build simple app stap by step getting familiar with visum structure.

First of all please refer to [MVP definition](http://www.wikiwand.com/en/Model–view–presenter) to be shure we talking about the same thing.
 
Now let's build our MVPed app. Cross the android Visum correspondes as View following android components: Activity, Fragment and adnroid.View (We refer to android.View mentioning package name to distinguish it from **View** from M**V**P).

Remember all logic that refers to ui, display stuff goes to your View. All logic refers to android specific problems which demand context stays in **View** (such as handling intents, broadcasts and so on). All business logic goes to **Presenter**. **Presenter** should not now anything about android or android packaged classes. This will make your testing much easier. **Model** of course all about data handeling.

Visum have abstract implementations for your **Views** and **Presenters**

##VisumPresenter
is a class that handles attachment and detachment of a **View**.
It's also empowered with rx steroids, which makes it handle your subscriptions making you not to worry about android **Views** lifecycle. All your rx subscriptions are to be unsubscribed on view detached.Use subscribe() method to gain this benefits.

##VisumView
Usually talking about **View** in context of Visum we talk about [**VisumView**](https://github.com/ragnor-rs/visum/blob/develop/src/main/java/io/reist/visum/view/VisumView.java).
VisumView is a **View** which attaches and detaches VisumPresenter.
But to make things not that simple and obvious Visum has some 'in house' implementation of VisumView:

* [VisumActivity](https://github.com/ragnor-rs/visum/blob/develop/src/main/java/io/reist/visum/view/VisumActivity.java), attaches presenter in onCreate(), detaches in onDestroy()
* [VisumAccountAuthenticatorActivity](https://github.com/ragnor-rs/visum/blob/develop/src/main/java/io/reist/visum/view/VisumAccountAuthenticatorActivity.java), the same as VisumActivity, but extended from AccountAuthenticatorActivity. For those who love android AuthenticatorManager.
* [VisumFragment](https://github.com/ragnor-rs/visum/blob/develop/src/main/java/io/reist/visum/view/VisumFragment.java), attaches presenter in onViewCreated() and when fragments becomes visible after being hidden, detaches in onDestroyView() and when fragment is hidden.
* [VisumWidget](https://github.com/ragnor-rs/visum/blob/develop/src/main/java/io/reist/visum/view/VisumWidget.java), For you, lover of custom android.Views! Attaches presenter in onAttachedToWindow(), detaches in onDetachedFromWindow().

If you navigated to one of the described above view. You could notice that **VisumViews** implementation are not that trivial as you could expect. This is because those have one more interface, that we hadn't talked yet. And that's whet Visum proudly presents you (**VisumClient**)[https://github.com/ragnor-rs/visum/blob/develop/src/main/java/io/reist/visum/VisumClient.java].

##VisumClient
Is another side of Visum. You can call it dark if you want. VisumClient helps you organize inversion of control.
Inversion of control is a powerful concept in programming (find out more)[https://www.wikiwand.com/en/Inversion_of_control]. Lately in android community (Dagger2)[http://google.github.io/dagger/] has become a standard of dependency injection, hence Visum as a modern library uses Dagger2 to help you with your very own DI.

Concept of VisumClient is very simple, but very helpful.
 