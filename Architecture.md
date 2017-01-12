The library encourages developers to use [Android Clean MVP architecture pattern] (http://fernandocejas.com/2015/07/18/architecting-android-the-evolution/) (kind of).

When the model is updated, the view also has to be updated to reflect the changes. Visum use [Supervision Controller](https://martinfowler.com/eaaDev/SupervisingPresenter.html) for implementing view updates. 


Here's a diagram showing visual in action. Classes in yellow is added feature. Find example [here](https://github.com/ragnor-rs/visum/tree/bb0bc224894be016c094d114a6410538b40369bc/demo/src/main).
![MVP diagram](https://github.com/Defuera/visum/blob/develop/MVP%20Class%20diagram.png?raw=true)