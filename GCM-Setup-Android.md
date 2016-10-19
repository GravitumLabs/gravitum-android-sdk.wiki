To begin, we'll obtain a Google Server API Key and Google Project Number (or Sender ID). These keys allow Gravitum to use Google Cloud Messaging send push notifications to the user devices.

Let's start with [Google Services Wizard](https://developers.google.com/mobile/add?platform=android&cntapi=gcm). Create the new application or choose the existing one you use for your game project. Gravitum service doesn't use your package name itself, so, you may leave *Android package name* an empty and provide it in future.

![screen5.png](https://gravitum.com/images/github/Android/2546548015-screen5.png)

Provide all the necessary data and press ***Choose and configure services***. It will take some time for a project to be created. 

Next step is to enable *Cloud Messaging* service for your application.
Press ***Enable Google Cloud Messaging*** as shown below

![screen6.png](https://gravitum.com/images/github/Android/3119432576-screen6.png)

If succeeded, the next popup will appear

![screen7.png](https://gravitum.com/images/github/Android/1790297780-screen7.png)

Note down your **Google Server API key** and  **Sender ID** . The Sender ID is also known as the Project Number. You'll need these in the next step when you install the OneSignal SDK.

Now that you have your Google Server API key and project number & it is time to setup the OneSignal push notification service.


Next Step: [Integrate the OneSignal SDK](https://github.com/GravitumLabs/gravitum-android-sdk/wiki/OneSignal-Integration). 