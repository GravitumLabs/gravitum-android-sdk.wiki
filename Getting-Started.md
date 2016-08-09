Gravitum is high volume and reliable analytics system for mobile applications. We support all major native and mobile platforms by providing dedicated SDKs for each platform. And an online dashboard for analytics monitoring and push campaigns flow setup.

### **Android Platform Specific Configuration**

If you will be releasing your game on Android platform, follow [this guide](https://github.com/GravitumLabs/gravitum-android-sdk/wiki/GCM-Setup-Android) to set up the required settings in Google Play Developer Console.


### **SDK Import**

The starting point is to create the brand new Android Studio project. But since you are here, I think, you already have one. So, let's import the SDK's core library into the project. All the following instructions will be illustrated with the screenshots, it will not take much time.

**1.** Right-click on your application module and choose _**Open Module Settings**_

![](https://bitbucket-assetroot.s3.amazonaws.com/repository/5aX4j6/2533432099-1.png?Signature=2o5BHaieWNov4xiTRqDkntOTtsE%3D&Expires=1470640681&AWSAccessKeyId=AKIAIWY5XSVPZPDQYRQQ&versionId=foZj5I1i8is.fOOED0q0MevmQ8KpUntm)


**2.** Click New Module button (_**+ button**_) in Project Structure window to add Gravitum core module into your Android Studio solution

![](https://bitbucket-assetroot.s3.amazonaws.com/repository/5aX4j6/2653880243-2.png?Signature=sat%2BstF7Je6QA6094PKs%2BCUCVKo%3D&Expires=1470641040&AWSAccessKeyId=AKIAIWY5XSVPZPDQYRQQ&versionId=T.Tt1bVeDlInjmKF8p_l6v7_fkuVMK0X)


**3.** Choose _**Import .JAR or .AAR Package**_ and click the Next button. Gravitum core library is actually the .AAR package, so, this option will be the right choice for you

![](https://bitbucket-assetroot.s3.amazonaws.com/repository/5aX4j6/87001248-3.png?Signature=6uezTcwkZyWa52IbGyVfghR%2FV%2B0%3D&Expires=1470641082&AWSAccessKeyId=AKIAIWY5XSVPZPDQYRQQ&versionId=mZVBIreb2HSAjmqsIYyiHdAlMcKF6Yux)


**4.** Find the .AAR package using the ellipsis button ... beside the File name field. Select the right file and press Finish button

![](https://bitbucket-assetroot.s3.amazonaws.com/repository/5aX4j6/949205563-4.png?Signature=PmoOsayiC5%2FMMzQMyGUFF4tck20%3D&Expires=1470641113&AWSAccessKeyId=AKIAIWY5XSVPZPDQYRQQ&versionId=bixhyKQg0dGg9xTOOBIbzZP4Ni61D2oV)


**5.** Keep the app's module selected, navigate to the _**Dependencies**_ tab and add the new module as a dependency by pressing Add (+) button. Select _**Module dependency**_ in the dependency type drop down menu

![](https://bitbucket-assetroot.s3.amazonaws.com/repository/5aX4j6/3227202085-5.png?Signature=p1KpVVqxVfw7bkNe62WDJpr8yNs%3D&Expires=1470641240&AWSAccessKeyId=AKIAIWY5XSVPZPDQYRQQ&versionId=1HGpGARwAH1QooM6B1Dr5MYcMHa7r3UR)


**6.** Select the **gravitum.core** module and click OK

![](https://bitbucket-assetroot.s3.amazonaws.com/repository/5aX4j6/2978553481-6.png?Signature=%2FLb18q5CS0xE04kwHUBcAXtSH%2Bg%3D&Expires=1470641292&AWSAccessKeyId=AKIAIWY5XSVPZPDQYRQQ&versionId=4ONHCYFQoyeNpFSkz5qfJw8MaNwJ.o2a)


**7.** The Gravitum module will be added to your app dependencies. Click OK in the Project Structure dialog window and Gradle sync process will start

![](https://bitbucket-assetroot.s3.amazonaws.com/repository/5aX4j6/2799024985-7.png?Signature=wAT7G7nCWrOA27nnAVfTlaj1RHo%3D&Expires=1470641342&AWSAccessKeyId=AKIAIWY5XSVPZPDQYRQQ&versionId=qGbUaVhQkQJo0rCBx9pzOgo.iVDEWCia)




**8.** Now after Gradle sync the gravitum.core module will be listed in your solution

![](https://bitbucket-assetroot.s3.amazonaws.com/repository/5aX4j6/1773742940-8.png?Signature=L1BgqhmJ%2Fc%2BkBv8snD9dZKgUJVw%3D&Expires=1470641345&AWSAccessKeyId=AKIAIWY5XSVPZPDQYRQQ&versionId=Nogn_mKAepxCsK6E_6VwP6ZSzURhs_xM)


Now it's time to dive into Android, configure all Gravitum Android SDK settings and start to programming your game-specific logic.

Initialize Gravitum Android SDK : [here](https://github.com/GravitumLabs/gravitum-android-sdk/wiki/SDK-Initialization)


