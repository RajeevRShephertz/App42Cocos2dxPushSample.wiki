Here are some necessary steps those are required for PushNotification integration in Android.

1. Create a project and get your Project No from [Google developer console] (https://cloud.google.com/console/project). It would be available in Overview section of your created project..
2. Select your created project and click on APIs option in Google developer console and enable Google Cloud Messaging for Android service.
3. Click on Credentials from left menu -> Create New Key -> Server Key.
4. Keep Accept requests from these server IP addresses as blank and click on Create button
5. Go to [AppHQ] (http://apphq.shephertz.com) console and click on PushNotification and select Android Settings in Settings option.
6. Select your app, select the GCM under Provider section and copy server key under push key section which is generated in Google developer console in above step and submit it.
7. Make following changes in your Android.mk file.
```
-->  Add "../../App42PushHelper/App42PushHelper.cpp" path in LOCAL_SRC_FILES.
-->  Add "$(LOCAL_PATH)/../../App42PushHelper" path in LOCAL_C_INCLUDES.
```
8. Add Plugin source classes and library files.
```
--> Add plugin source from PushPlugin/Android folder to your src folder of Android project with same directory structure "app42/push/coco"
--> Copy .jar files from PushPlugin/Android/libs folder to your libs folder of projAndroid.
```
__9 AndroidManifest.xml file Changes:__ If you are customizing your own Android application.
So make following changes in your AndroidManifest.xml using this sample's AndroidManifest.xml file.

1. Add following permission in your AndroidManifest.xml file.

```
   <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.VIBRATE" />

    <!-- GCM requires a Google account. -->
    <uses-permission android:name="android.permission.GET_ACCOUNTS" />

    <!-- Keeps the processor from sleeping when a message is received. -->
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <!--
     Creates a custom permission so only this app can receive its messages.

     NOTE: the permission *must* be called PACKAGE.permission.C2D_MESSAGE,
           where PACKAGE is the application's package name.
    -->
    <permission
        android:name="com.shephertz.sample.permission.C2D_MESSAGE"
        android:protectionLevel="signature" />

    <uses-permission android:name="com.shephertz.sample.permission.C2D_MESSAGE" />

    <!-- This app has permission to register and receive data message. -->
    <uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />

```

2.Add Receiver component in your Androidmanifest.xml file.

```
     <receiver
            android:name="app42.push.coco.App42GCMReceiverr"
            android:permission="com.google.android.c2dm.permission.SEND" >
            <intent-filter>
                <!-- Receives the actual messages. -->
                <action android:name="com.google.android.c2dm.intent.RECEIVE" />
                <!-- Receives the registration id. -->
                <action android:name="com.google.android.c2dm.intent.REGISTRATION" />
                <!-- Your package name here -->
                <category android:name="com.shephertz.sample" />
            </intent-filter>
        </receiver>

```
3.Declare Service in your AndroidManifest.xml file.

```
 <service android:name="app42.push.coco.App42GCMService" >
        </service>
```
4.Replace "app42.push.coco.App42GCMService" with your application package name in AndroidManifest.xml file.




# Design Details:

__1. Send GCM Registration Id from Android Native__ When device Registration is taken place on GCM, you will get registrationId from GCM, that required to send on Cocos2d side.
 
```
1. You will get registartionId in App42GCMService.java file
@Override
	protected void onRegistered(Context context, String registrationId) {
		try {
			Log.i("App42Push", "Device registered: regId = " + registrationId);
			PushHelper.sendRegId(registrationId);
		} catch (Throwable e) {
			Log.e("App42 Exception", e.getMessage());
		}
	}

2. Send This RegistationId to Cocos2dx side using code written PushHelper.java file.

    public static native void sendRegId(String regId);
```

__2. Send PushNotification from Android Native__ Whenever you will receive PushMessage you need to send it to cocos2dx side.
 
```
1. You will get Push Message in App42GCMService.java file
	@Override
	protected void onMessage(Context context, Intent intent) {
		Bundle b = intent.getExtras();
		String message = (String) b.get("message");
		Log.i("App42Push", "Received message " + message);
		notificationMessage = message;
		generateNotification(context, message);
		try {
			PushHelper.sendMessage(message);
		} catch (Throwable e) {
			Log.e("App42 Exception", e.getMessage());
		}
	}

2. Send This Push Message to Cocos2dx side using code written PushHelper.java file.

     public static native void sendMessage(String message);
```
__2. Customize Notification UI__ If you want to customize your Android Notification UI, you can make appropriate changes in "generateNotification" function written in App42GCMService.java file.
```
                   notificationIntent.setFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP
			| Intent.FLAG_ACTIVITY_SINGLE_TOP);
			PendingIntent intent = PendingIntent.getActivity(context, 0,
			notificationIntent, PendingIntent.FLAG_UPDATE_CURRENT);
			Notification notification = new NotificationCompat.Builder(context)
			.setContentTitle("App42Sample").setContentText(message)
			.setContentIntent(intent)
			.setSmallIcon(android.R.drawable.ic_dialog_info).setWhen(when)
			.setNumber(++msgCount).setLargeIcon(getBitmapFromAssets())
			.setLights(Color.YELLOW, 1, 2).setAutoCancel(true).build();
			notification.defaults |= Notification.DEFAULT_SOUND;
			notification.defaults |= Notification.DEFAULT_VIBRATE;
			notificationManager.notify(0, notification);

```