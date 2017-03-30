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