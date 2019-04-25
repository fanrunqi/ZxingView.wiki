Welcome to the ZxingView wiki!

###  1. Getting started

**Step 1**.  Add it in your root build.gradle :
```
	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
```
**Step 2**. Add the dependency
```
dependencies {
           implementation 'com.github.fanrunqi:ZxingView:VERSION_CODE'
	}
```
Click here to view the latest [VERSION_CODE](https://github.com/fanrunqi/ZxingView/releases)

###  2. Quick use

**Step 1**.  Configure your scan code Activity manifest Attributes
If you need to rotate, add this:
```
android:configChanges="orientation|screenSize|screenLayout"
```
or lock screen Orientation:
```
android:screenOrientation="portrait"  // landscape
```

