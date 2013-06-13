Remember that if you build the module from source, you must remove the build directories of any projects that use the module and rebuild those projects!

## iOS

Requirements:

* Xcode 4.2.x or later.
* Titanium SDK 3.1.0.GA or later

1. Clone the source code using `git clone git@github.com:pegli/ti_touchdb.git`
1. cd to ti_touchdb and run `git submodule update --init --recursive`.
1. cd `mobile/ios` and edit `titanium.xcconfig`:
  * Ensure that the TITANIUM_HOME variable file points to your Titanium SDK installation (default is `$(HOME)/Library/Application Support/Titanium`).
  * Ensure that the TITANIUM_SDK_VERSION is set to an installed SDK.
1. Build the module with `./build.py` and copy the module file to `$TITANIUM_HOME` or your project's root directory.

## Android

Requirements:

* Android SDK r22.0.1 or later with API 13 or later installed
* Android NDK r8e or later
* Titanium SDK 3.1.0.GA or later

*NOTE* Until the 3.1.1.GA SDK is released, please see [this blog post]
(http://developer.appcelerator.com/blog/2013/05/updating-to-android-r22-tools.html) for instructions
on using Android r22 with Titanium.

The Android build uses a file named `build.properties` to determine the location of the Titanium and Android SDKs.  Create this file in the `ti_touchdb/mobile/android` directory and set the following properties appropriately for your system:

    titanium.platform=/Users/YOURUSERNAME/Library/Application Support/Titanium/mobilesdk/osx/3.1.0.GA/android
    android.platform=/usr/local/Cellar/android-sdk/r22.0.1/platforms/android-8
    android.ndk=/usr/local/Cellar/android-ndk/r8e
    google.apis=/usr/local/Cellar/android-sdk/r22.0.1/add-ons/addon-google_apis-google-8

The example above shows where the Android SDK and Google APIs will be if you used Homebrew to install them on an OSX system.

1. Clone the source code using `git clone git@github.com:pegli/ti_touchdb.git`
1. cd to ti_touchdb and run `git submodule update --init --recursive`.
1. cd to `mobile/android/vendor/couchbase-lite-android/CouchbaseLiteProject` and create a
   file named `local.properties` with location of your Android SDK.  For homebrew users, the file
   will read:

    sdk.dir=/usr/local/opt/android-sdk
1. Run `./gradlew assembleDebug` to build the debug version of the Couchbase Lite modules.
1. `cd ../../..` and run `ant dist`.  The module will be located in the `dist` directory.