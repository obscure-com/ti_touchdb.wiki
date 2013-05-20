Remember that if you build the module from source, you must remove the build directories of any projects that use the module and rebuild those projects!

## iOS

Requirements:

* Xcode 4.2.x or later.
* Titanium SDK 3.1.0.GA or later

1. Clone the source code using `git clone git@github.com:pegli/ti_touchdb.git`
1. Cd to ti_touchdb and run `git submodule init` and `git submodule update`.
1. cd `mobile/ios` and edit `titanium.xcconfig`:
  * Ensure that the TITANIUM_HOME variable file points to your Titanium SDK installation (default is `$(HOME)/Library/Application Support/Titanium`).
  * Ensure that the TITANIUM_SDK_VERSION is set to an installed SDK.
1. Build the module with `./build.py` and copy the module file to `$TITANIUM_HOME` or your project's root directory.

## Android

Requirements:

* Android SDK r21.1 or later
* Android NDK r8d or later
* Titanium SDK 3.1.0.GA or later

The Android build uses a file named `build.properties` to determine the location of the Titanium and Android SDKs.  Create this file in the `ti_touchdb/mobile/android` directory and set the following properties appropriately for your system:

    titanium.platform=/Users/paul/Library/Application Support/Titanium/mobilesdk/osx/3.1.0.GA/android
    android.platform=/usr/local/Cellar/android-sdk/r21.1/platforms/android-8
    android.ndk=/usr/local/Cellar/android-ndk/r8e
    google.apis=/usr/local/Cellar/android-sdk/r21.1/add-ons/addon-google_apis-google-8

The example above shows where the Android SDK and Google APIs will be if you used Homebrew to install them on an OSX system.

1. Clone the source code using `git clone git@github.com:pegli/ti_touchdb.git`
1. Cd to ti_touchdb and run `git submodule init` and `git submodule update`.
1. Cd to `mobile/android/vendor/couchbase-lite-android/Couchbase-Lite-Android`.
1. Run `android update project --path .` to generate the required `local.properties` file.
1. Run `ant debug` to create the Couchbase Lite JAR.
1. `cd ../../..` and run `ant dist`.  The module will be located in the `dist` directory.