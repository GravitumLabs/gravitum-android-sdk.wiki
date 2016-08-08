# OneSignal Integration

Gravitum uses the OneSignal platform for processing a push notification. In order to use Gravitum's intelligent player retention features, you must integrate the OneSignal SDK with your game.

## Android SDK Installation (Android Studio)

### 1. Gradle Setup 

**1.1** Open your build.gradle (Module: app) file and add the following to your dependencies.

```ruby
dependencies {
    compile 'com.onesignal:OneSignal:3.+@aar'
    
    compile 'com.google.android.gms:play-services-gcm:+'
}
```

**1.2** In the same build.gradle file, add the following in your android > defaultConfig section below your ```applicationId```.

* Update ```PUT YOUR ONESIGNAL APP ID HERE``` with your OneSIgnal app id
* Update ```PUT YOUR GOOGLE PROJECT NUMBER HERE``` with your Google Project number.

```ruby
android {
    defaultConfig {
        manifestPlaceholders = [manifestApplicationId: "${applicationId}",
                                onesignal_app_id: "PUT YOUR ONESIGNAL APP ID HERE",
                                onesignal_google_project_number: "PUT YOUR GOOGLE PROJECT NUMBER HERE"]
    }
 }
```

![](https://files.readme.io/BKeaFC4ISN6RA2O7ULMI_AndroidStudioOneSignal2.0GradleSetup.png)


### 2. Add Required Code

**2.1** Add the following to the onCreate method on your Application class.

```ruby
import com.onesignal.OneSignal;

public class YourAppClass extends Application {
   @Override
   public void onCreate() {
      super.onCreate();
      OneSignal.startInit(this).init();
   }
}
```


Now it's time to dive into Android, configure all Gravitum Android SDK settings and start to programming your game-specific logic.

Initialize Gravitum Android SDK : [here](https://github.com/GravitumLabs/gravitum-android-sdk/wiki/SDK-Initialization)
