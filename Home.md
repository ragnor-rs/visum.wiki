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
Usually talking about **View** in context of Visum we talk about [**VisumView**](https://github.com/ragnor-rs/visum/blob/develop/src/main/java/io/reist/visum/view/VisumView.java)