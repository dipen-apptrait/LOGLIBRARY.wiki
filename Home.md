# Welcome to the LOGLIBRARY wiki!

## Steps to use LOGLIBRARY

**1. Import via Gradle**

Right now this library only supports gradle. So you can only add this library by adding gradle dependencies. 

You need to add following gradle dependencies in yours ```project/build.gradle```(Root gradle file):
```
>     allprojects {
>         repositories {
>             jcenter()
>             maven { url "https://jitpack.io" }
>         }
>    }
>
```
And add following gradle dependencies in your ```app/build.gradle```:


>      dependencies {
>            compile 'com.github.dipen-apptrait:LOGLIBRARY:0.1.0'
>      }


**2. Start logging**

Now open your activity
 
 - To log an error write 
 ```LogLib.logError("This is an Error");```

 - To log an info message 
 ```LogLib.logInfo("This is an Info Message");```

 - To log a debug message  
 ```LogLib.logDebug("This is a Debug Message");```

**3. Build and Run application**

**4. Open Logcat window and you can see a log messages as attached.** 

![logcat-image](http://apptraitsolutions.com/images/logcat.png)
