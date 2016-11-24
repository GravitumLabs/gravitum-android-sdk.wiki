### **SDK Import**

 Let's start by importing the SDK's core library into the project. All the following instructions will be illustrated with the screenshots, it will not take much time.

**1.** Right-click on your application module and choose _**Open Module Settings**_

![1.png](http://gravitum.com/images/github/Android/2533432099-1.png)



**2.** Click New Module button (_**+ button**_) in Project Structure window to add the Gravitum core module into your Android Studio solution.

![2.png](http://gravitum.com/images/github/Android/2653880243-2.png)


**3.** Choose _**Import .JAR or .AAR Package**_ and click the Next button. Gravitum core library is actually the .AAR package. So this option will be the right choice for you.

![3.png](http://gravitum.com/images/github/Android/87001248-3.png)



**4.** Find the .AAR package using the ellipsis button ... beside the File name field. Select the right file and press Finish button.

![4.png](http://gravitum.com/images/github/Android/949205563-4.png)


**5.** Keep the app's module selected, navigate to the _**Dependencies**_ tab and add the new module as a dependency by pressing Add (+) button. Select _**Module dependency**_ in the dependency type drop down menu

![5.png](http://gravitum.com/images/github/Android/3227202085-5.png)


**6.** Select the **gravitum.core** module and click OK

![6.png](http://gravitum.com/images/github/Android/2978553481-6.png)

**7.** The Gravitum module will be added to your app dependencies. Click OK in the Project Structure dialog window and Gradle sync process will start

![7.png](http://gravitum.com/images/github/Android/2799024985-7.png)




**8.** Now after Gradle sync the gravitum.core module will be listed in your solution

![8.png](http://gravitum.com/images/github/Android/1773742940-8.png)


**Important:** Please, check that you have all the required Google Play Services dependencies in your *build.gradle* file. Open *build.gradle (Module: app)* file and add following dependencies:

```
#!XML

compile 'com.google.android.gms:play-services-iid:9.6.1'
compile 'com.google.android.gms:play-services-gcm:9.6.1'
compile 'com.google.android.gms:play-services-base:9.6.1'
compile 'com.google.android.gms:play-services-basement:9.6.1'
```

For this example Google Play Services libs v9.6.1 have been used, but feel free to select the latest version of these libraries for your project build.


Now it's time to dive into Android, configure all Gravitum Android SDK settings and start to programming your game-specific logic.

Initialize Gravitum Android SDK : [here](https://github.com/GravitumLabs/gravitum-android-sdk/wiki/SDK-Initialization)


