Gravitum is high volume and reliable analytics system for mobile applications. We support all major native and mobile platforms by providing dedicated SDKs for each platform. And an online dashboard for analytics monitoring and push campaigns flow setup.

### **SDK Import**

The starting point is to create the brand new Android Studio project. But since you are here, I think, you already have one. So, let's import the SDK's core library into the project. All the following instructions will be illustrated with the screenshots, it will not take much time.

**1.** Right-click on your application module and choose _**Open Module Settings**_

![1.png](https://bitbucket.org/repo/5aX4j6/images/2533432099-1.png)
![Drag_&_Drop.png](https://bitbucket.org/repo/eqr5aR/images/2934060367-Drag_&_Drop.png)


**2.** Click New Module button (_**+ button**_) in Project Structure window to add Gravitum core module into your Android Studio solution

![2.png](https://bitbucket.org/repo/5aX4j6/images/2653880243-2.png)


**3.** Choose _**Import .JAR or .AAR Package**_ and click the Next button. Gravitum core library is actually the .AAR package, so, this option will be the right choice for you

![3.png](https://bitbucket.org/repo/5aX4j6/images/87001248-3.png)



**4.** Find the .AAR package using the ellipsis button ... beside the File name field. Select the right file and press Finish button

![4.png](https://bitbucket.org/repo/5aX4j6/images/949205563-4.png)


**5.** Keep the app's module selected, navigate to the _**Dependencies**_ tab and add the new module as a dependency by pressing Add (+) button. Select _**Module dependency**_ in the dependency type drop down menu

![5.png](https://bitbucket.org/repo/5aX4j6/images/3227202085-5.png)


**6.** Select the **gravitum.core** module and click OK

![6.png](https://bitbucket.org/repo/5aX4j6/images/2978553481-6.png)

**7.** The Gravitum module will be added to your app dependencies. Click OK in the Project Structure dialog window and Gradle sync process will start

![7.png](https://bitbucket.org/repo/5aX4j6/images/2799024985-7.png)




**8.** Now after Gradle sync the gravitum.core module will be listed in your solution

![8.png](https://bitbucket.org/repo/5aX4j6/images/1773742940-8.png)



Now it's time to dive into Android, configure all Gravitum Android SDK settings and start to programming your game-specific logic.

Initialize Gravitum Android SDK : [here](https://github.com/GravitumLabs/gravitum-android-sdk/wiki/SDK-Initialization)


