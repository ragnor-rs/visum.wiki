(this page is out of date)

### Create new package
Create new package side by side with core and app packages. The package should have the following structure:

io.reist.sanbox  
|_app  
|_feature   
&nbsp;&nbsp;&nbsp;| |  
&nbsp;&nbsp;&nbsp;| |_model (model layer contains repository, data sources)  
&nbsp;&nbsp;&nbsp;| |_view (fragments, activities, views and views interfaces)  
&nbsp;&nbsp;&nbsp;| |_presenter (contain presenter)  

### Create your view and presenter
Implement your view (activity or fragment) and presenter and make them inherit `VisumFragment<P>` (`VisumActivity<P>`) and `VisumPresenter<V>` which provides clean interfaces with simple instructions.
Your Activity/Fragment should also implement View interface.

Create you view interface
FeatureView is an interface describing interaction between View and Presenter
```java
public interface FeatureView {
  /*  some methods which modifed view  */
}
```

```java
@Singleton
public class FeaturePresenter extends VisumPresenter<FeatureView> {
    public static final int VIEW_ID_FEATURE = 101;

    @Override
    protected void onViewAttached(int viewId, @NonNull FeatureView view) {
        view.someMethod();
    }
}
```

```java
public class FeatureFragment extends BaseFragment<FeaturePresenter> implements FeatureView
    @Inject
    FeaturePresenter presenter;

    public FeatureFragment() {
        super(FeaturePresenter.VIEW_ID_FEATURE, R.layout.fragment_feature);
    }
 
    /*  implementation of FeatureView  */
    
    @NonNull
    @Override
    public UserListPresenter getPresenter() {
        return mPresenter;
    }
```

### Creating Dagger2 subcomponent
```java
@Singleton
@Subcomponent
public interface FeatureComponent {
    void inject(FeatureFragment featureFragment);
}
```

This is made to provide simple api of creating feature-scoped components. Register your component in [SandboxComponent](https://github.com/ragnor-rs/visum/blob/4bb88cfd5f0be69e551a83345058cb8ce046a9ac/demo/src/main/java/io/reist/sandbox/app/SandboxComponent.java#L39) method.
```java
@Singleton
@Subcomponent
public interface SandboxComponent
    /* ... */

    FeatureComponent featureComponent();
}
```

### Subscribers

VisumPresenter manages rx.Subscriptions which are used to populate the attached views. 

```java
@Singleton
public class FeaturePresenter extends VisumPresenter<FeatureView> {
    public static final int VIEW_ID_FEATURE = 101;

    private final FeatureService featureService;

    @Inject
    public FeaturePresenter(FeatureService featureService) {
        this.featureService = featureService;
    }

    @Override
    protected void onViewAttached(int viewId, @NonNull FeatureView view) {
       subscribe(viewId, featureService.getData(), new Subscriber<FeatureResponse>() {
            
            /* ... */

            @Override
            public void onNext(FeatureResponse featureResponse) {
                view.showResponse(feautureResponse)
            }
        });
    }
}
```


### Good to go
This is pretty much it. You can start coding your beautiful feature now.