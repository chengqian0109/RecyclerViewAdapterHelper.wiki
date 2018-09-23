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
        implementation 'com.github.chengqian0109:BaseRecyclerViewAdapterHelper:VERSION_CODE'
}
```
## Features
* 1.It uses rxbinding to setOnClickListener.
* 2.It uses Lifecycle framework component to manager adapters's rx lifecycle.
* 3.It can set duration for Obverable.throttleFirst() method. 
```
Note: The unit is milliseconds here.
```