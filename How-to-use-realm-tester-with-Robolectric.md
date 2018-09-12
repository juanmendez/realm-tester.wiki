All sorts of configurations will throw errors, so to stay away simply do the following in your Application or any other Android component.

```java
Realm.init(this);
Realm realm = Realm.getDefaultInstance();
```

If you still want to apply your configurations, declared them in a non-Android component, such as the case of using [Dagger](http://square.github.io/dagger/). Thereafter, you need to include that dependency in your Robolectric test.

In the snippet below [RealmDependencies](https://github.com/juanmendez/Mocking-Realm/blob/master/demo/app/src/main/java/info/juanmendez/mockrealmdemo/RealmDependencies.java) keeps up with configurations. Therefore, it must be included at `@PrepareForTest` in [RobolectricTests](https://github.com/juanmendez/Mocking-Realm/blob/master/demo/app/src/test/java/info/juanmendez/mockrealmdemo/RobolectricTests.java#L38). 

```java
@RunWith(RobolectricTestRunner.class)
...
@PrepareForTest({...RealmDependencies.class })
public class RobolectricTests {
```

Dagger2 might have some casting exceptions with Powermock, so [I answered in stackoverflow](http://stackoverflow.com/questions/34278590/how-do-you-cast-runtimeenvironment-application/43297632#43297632) a simple solution. This is what my test looks like.

```Java
@RunWith(RobolectricTestRunner.class)
@Config(constants = BuildConfig.class, sdk = 21 )
@PowerMockIgnore({"org.mockito.*", "org.robolectric.*", "android.*"})
@PrepareForTest({Realm.class, RealmConfiguration.class, RealmQuery.class, RealmResults.class,
        RealmList.class, RealmCore.class, RealmObject.class, /*Dagger dependency!!!*/, RealmProvider.class})
public class DaggerMockRealmTester{

    @Rule
    public PowerMockRule rule = new PowerMockRule();

    Realm realm;
    MainActivity activity;

    @Before
    public void before() throws Exception {

        RealmTester.prepare();
        realm = Realm.getDefaultInstance();

        App appMocked = PowerMockito.mock(App.class);
        App.setAppComponent(DaggerAppComponent.builder().appModule(new AppModule(appMocked)).build());

        activity = Robolectric.setupActivity(MainActivity.class);
    }
...
```