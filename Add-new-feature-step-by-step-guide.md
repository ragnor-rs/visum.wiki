(this page is out of date)

### Create new package
Create new package side by side with core and app packages. The package should have the following structure:

io.reist.sendbox<br /> 
|_core<br /> 
|_app<br /> 
|_mynewfeature<br /> 
  |_mvp<br /> 
  | |_model<br /> 
  | |_view<br /> 
  | |_presenter<br /> 
  |_di (optional)

### Create your view and presenter
Implement your view (activity or fragment) and presenter (business logic layer) and make them inherit BaseFragment (BaseActivity) and BasePresenter which provides clean interfaces with simple instructions.
Your Activity/Fragment should also implement View interface. Like so
```
public class TestFragment extends BaseFragment<TestPresenter, TestComponent> implements TestView 
```
TestView is an interface describing interaction between View and Presenter

### Creating dagger2 component
BaseFragment make you implement inject method.
Which should look like so:
```
@Override
protected void inject(Object component) {
    ((TestComponent) component).inject(this);
}
```

This is made to provide simple api of creating feature-scoped components. Register your component in [SandboxApplication.buildComponentFor()](https://github.com/ragnor-rs/mvp-sandbox/blob/develop/app%2Fsrc%2Fmain%2Fjava%2Fio%2Freist%2Fsandbox%2Fapp%2FSandboxApplication.java#L25) method.

### Good to go
This is pretty much it. You can start coding your beautiful feature now