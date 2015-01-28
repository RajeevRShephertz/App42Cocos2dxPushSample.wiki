To configure Push Notifications for iOS Apps/games; first you should have:

   -A new App ID and provisioning profile for each App that uses push, as well as a SSL certificate for
    the server. To do this you should have an iOS Developer Program membership on [iOS Dev Center](https://developer.apple.com/ios).

   -A Server and this is where App42 Push Service comes into the picture.

__Note:__ If you are new to Push Notifications for iOS or App42 , you can go through our [Tutorial](http://api.shephertz.com/tutorial/Push-Notification-iOS/), it will help you with creating certificates provisioning profiles and p12 file.

Once you have all above mentioned prerequisites then let's integrate the plugin files related to iOS:

1.Copy below mentioned files to folder proj.ios_mac->ios
      -App42Bridge(.h & .mm)
      -AppController+App42PushExt(.h & .mm)

2.Open the project in xcode and add above files to the project under ios group.

3.Drag and drop App42PushHelper folder from your project folder to xcode project.

When you are done with above steps, your xcode project navigator should look like:![ScreenShot](https://github.com/RajeevRShephertz/App42Cocos2dxPushSample/blob/master/Images/Screen%20Shot%202015-01-27%20at%2011.59.26%20am.png)

