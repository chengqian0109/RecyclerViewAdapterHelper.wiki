## Getting started
- 1.Add it in your root build.gradle at the end of repositories:
```
allprojects {
	repositories {
		...
		maven { url "https://jitpack.io" }
	}
}
```
- 2.Add the dependency to your module:
```
dependencies {
        implementation 'com.github.chengqian0109:RecyclerViewAdapterHelper:1.0.0'
}
```
## Features
* 1.It uses rxbinding to setOnClickListener.
* 2.It uses Lifecycle framework component to manage adapters's rx objects lifecycle.
* 3.It can set duration for Obverable.throttleFirst() method. 
```
BaseQuick.setDurationMilliSeconds(long duration);
```
**Note: The duration unit is milliseconds here, and it's a global settting.
Its default value is 1500 milliseconds.**