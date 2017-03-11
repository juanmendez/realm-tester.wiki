All sorts of configurations will throw errors, so to stay away simply do the following in your Application or any other Android component.

```java
Realm.init(this);
Realm realm = Realm.getDefaultInstance();
```