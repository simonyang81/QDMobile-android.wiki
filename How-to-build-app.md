This article is based on the Ubuntu Linux 14.04

##### Install and configure Java environment
* You can download JDK8 from http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
* Use `java -version` to check your java configuration, If everything was done correctly, you should see the following  
  
<img src="https://github.com/simonyang81/QDMobile-android/raw/master/screenshots/screenshot_java_version.png" width="500px" />

##### Install and configure Android SDK
Android Developer Link: http://developer.android.com/index.html  
Use `sh android` to install android sdk after you download it, you should see the following 
   
<img src="https://github.com/simonyang81/QDMobile-android/raw/master/screenshots/screenshot_android_installation.png" width="500px" />
<img src="https://github.com/simonyang81/QDMobile-android/raw/master/screenshots/screenshot_android_sdk_manager.png" width="500px" />  
  
Configure SDK environment, may need to install lib32z1 lib32ncurses5 lib32bz2-1.0 lib32stdc++6
  
Execute `adb`, you should see the following if the configuration is successfully
  
<img src="https://github.com/simonyang81/QDMobile-android/raw/master/screenshots/screenshot_adb.png" width="500px" />
  
##### Install and configure Android NDK
Android Developer Link: http://developer.android.com/index.html  
  
Execute `ndk-build -v` to check your NDK configuration, you should see the following  
  
<img src="https://github.com/simonyang81/QDMobile-android/raw/master/screenshots/screenshot_android_ndk.png" width="500px" />  
  
##### Install dependent packages
You'll need following package you may need to adapt depending to your distribution packages names  
`subversion git quilt unzip wget swig2.0 python make yasm`  
  
The following is screenshot for installing subversion  
  
 <img src="https://github.com/simonyang81/QDMobile-android/raw/master/screenshots/screenshot_subversion.png" width="500px" />