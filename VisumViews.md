Default implementations of `VisumView`:

* [VisumActivity](https://github.com/ragnor-rs/visum/blob/bb0bc224894be016c094d114a6410538b40369bc/library/src/main/java/io/reist/visum/view/VisumActivity.java), attaches presenter in `onCreate()`, detaches in `onDestroy()`
* [VisumAccountAuthenticatorActivity](https://github.com/ragnor-rs/visum/blob/bb0bc224894be016c094d114a6410538b40369bc/library/src/main/java/io/reist/visum/view/VisumAccountAuthenticatorActivity.java), the same as `VisumActivity`, but extended from `AccountAuthenticatorActivity`. For those who love Android `AuthenticatorManager`.
* [VisumFragment](https://github.com/ragnor-rs/visum/blob/bb0bc224894be016c094d114a6410538b40369bc/library/src/main/java/io/reist/visum/view/VisumFragment.java), attaches presenter in `onViewCreated()` and when fragments becomes visible after being hidden, detaches in `onDestroyView()` and when fragment is hidden.
* [VisumWidget](https://github.com/ragnor-rs/visum/blob/bb0bc224894be016c094d114a6410538b40369bc/library/src/main/java/io/reist/visum/view/VisumWidget.java), For you, lover of custom Android.Views! Attaches presenter in `onAttachedToWindow()`, detaches in onDetachedFromWindow().
