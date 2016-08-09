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
      OneSignal.startInit(this)
                .setNotificationOpenedHandler(new ExampleNotificationOpenedHandler())
                .init();
   }
}
```

### 3. Obtaining Player ids

**3.1** Add the following to the onCreate method on your Application class after the OneSignal init.

* OneSignal Handler function for when the OneSignal PlayerID is available.
* See: https://documentation.onesignal.com/docs/android-sdk-api#IdsAvailableHandler

```ruby
   
 OneSignal.idsAvailable(new OneSignal.IdsAvailableHandler() {
            @Override
            public void idsAvailable(String userId, String registrationId) {
                if (registrationId != null)
                  Analytics.SetDevicePushToken(userId);
            }
        });
```

**Note:** _Analytics.SetDevicePushToken(userId)_: This would Request the  OneSignal userID. Required for Gravitum - OneSignal integration


### 4. Opened Notification Handler 

**3.1** Add the following when a notification is opened. 

* This handler is called when the player opens the notification received. 
* See: https://documentation.onesignal.com/docs/android-sdk-api#NotificationOpenedHandler

```ruby
 private class ExampleNotificationOpenedHandler implements OneSignal.NotificationOpenedHandler {
        @Override
        public void notificationOpened(OSNotificationOpenResult openedResult) {
            OSNotificationAction.ActionType actionType = openedResult.action.actionType;
            JSONObject data = openedResult.notification.payload.additionalData;

            String customKey = data.optString("msgid", null);

            HashMap<String, Object> pushdata = new HashMap<>();
            pushdata.put("messageID", customKey);
            pushdata.put("Status","Opened");


            Analytics.SendEvent("pushEvent", pushdata);
        }
    }
```

**Note:**  If you are currently using OneSignal and have an existing OneSignal notification handler. Please add only this Gravitum code.
       
```ruby 
          String customKey = data.optString("msgid", null);

            HashMap<String, Object> pushdata = new HashMap<>();
            pushdata.put("messageID", customKey);
            pushdata.put("Status","Opened");


            Analytics.SendEvent("pushEvent", pushdata); 
```


