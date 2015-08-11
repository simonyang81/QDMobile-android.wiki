This article is based on the Ubuntu Linux 14.04

##### Install and configure Java environment
* You can download JDK8 from http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
* Use `java -version` to check your java configuration, If everything was done correctly, you should see the following  
  
<img src="https://github.com/simonyang81/QDMobile-android/raw/master/screenshots/screenshot_java_version.png" width="500px" />

##### Install and configure Android SDK
Android Developer Link: http://developer.android.com/index.html.  
Use `sh android` to install android sdk after you download it, you should see the following 
   
<img src="https://github.com/simonyang81/QDMobile-android/raw/master/screenshots/screenshot_android_installation.png" width="500px" />
<img src="https://github.com/simonyang81/QDMobile-android/raw/master/screenshots/screenshot_android_sdk_manager.png" width="500px" />  
  
Configure SDK environment, may need to install lib32z1 lib32ncurses5 lib32bz2-1.0 lib32stdc++6
  
execute `adb`, you should see the following if the configuration is successfully