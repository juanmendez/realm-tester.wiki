To include do the following:

@root's build.gradle
```Groovy
allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
```

@app's build.gradle
```Groovy
dependencies {
                ...
	        testCompile 'com.github.juanmendez:Mocking-Realm:master-SNAPSHOT'
	}
```

[To find out more visit this repository in jitpack.io](https://jitpack.io/#juanmendez/Mocking-Realm)
