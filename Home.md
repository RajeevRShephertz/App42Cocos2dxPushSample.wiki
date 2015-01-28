Welcome to the App42Cocos2dxPushSample wiki!

We have been facing a lot of problems while configuring push notification while working with cocos2dx. So, we decided to come up with push plugins that will help cocos2dx users in integrating cross-platform push.

To make it easy to understand, we have created a [sample project](https://github.com/RajeevRShephertz/App42Cocos2dxPushSample).
Here we will walk you through step-by-step integration process by taking the examples from the sample we created.

__Configuring project for push__

1.Copy App42PushHelper folder to the project folder parallel to classes folder.
2.Let's do some platform dependent settings:

[iOS](https://github.com/RajeevRShephertz/App42Cocos2dxPushSample/wiki/iOS).

[Android](https://github.com/RajeevRShephertz/App42Cocos2dxPushSample/wiki/Android).

__Using the plug-in:__

1.Include App42PushHelper.h to class where you want to use the plugin(In the sample we are using it in
  TestPushNotificationService class) as follows:
```
#include "App42PushHelper.h"
```
2.Define two callback functions in the class one for getting the device token and other for getting push messages as follows:
```
/**
 * Callback where you will get device token when device is registered successfully
 */
void TestPushNotificationService::deviceDidRegisteredToAPNSWithDeviceToken(const char* deviceToken)
{
    log("deviceToken = %s",deviceToken);
}

/**
 * Callback where you will receive push meassges
 */
void TestPushNotificationService::didReceivePushNotification(const char* pushMsg)
{
    log("Message = %s",pushMsg);
}
```
3.Set the callback function to receive your push messages already defined in step-2 as follows:
```
//Add this line in init function of the class you are working as we have added in the sample
App42PushHelper::setPushCallBack(CC_CALLBACK_1(TestPushNotificationService::didReceivePushNotification, this));
```

4.Register your device to APNS as follows:
```
App42PushHelper::registerForPush(CC_CALLBACK_1(TestPushNotificationService::deviceDidRegisteredToAPNSWithDeviceToken, this));
```
Here we are calling "registerForPush" function of App42PushHelper class. The callback function "deviceDidRegisteredToAPNSWithDeviceToken" will be called by the plug-in once the device is registered successfully to APNS.You will be getting deviceToken in this function.
The above statement can be called whenever you want to register your device for push, normally in the init method of the working class.

5.Register your device to App42 Cloud:
When you get device token successfully in the callback "deviceDidRegisteredToAPNSWithDeviceToken", you can register your device to App42 Cloud as follows:
```
/**
 * Callback where you will get device token when device is registered successfully
 */
void TestPushNotificationService::deviceDidRegisteredToAPNSWithDeviceToken(const char* deviceToken)
{
    registerDeviceToken(deviceToken);
}

void TestPushNotificationService::registerDeviceToken(const char *deviceToken)
{
    PushNotificationService *pushService = App42API::BuildPushNotificationService();
    const char* userName = "Shephertz";
    DeviceType deviceType = APP42_IOS;
    pushService->RegisterDeviceToken(deviceToken, userName, deviceType, app42callback(TestPushNotificationService::onPushRequestCompleted, this));
}
```
6.Sending Push:
If you have successfully completed all the above steps then you are all set to send push messages cross- platform using App42 Cloud.