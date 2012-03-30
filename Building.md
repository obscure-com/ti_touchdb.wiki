Remember that if you build the module from source, you must remove the build directories of any projects that use the module and rebuild those projects!

## iOS

Requirements:

* Xcode 4.2.x or later.
* Titanium SDK 1.8.2 or later

Ensure that the TITANIUM_SDK variable in the `titanium.xcconfig` file points to your Titanium SDK installation (default is `$(HOME)/Library/Application Support/Titanium`).

Build the module with `./build.py`.

## Android

Requirements:

* Android SDK r16 or later
* Android NDK r6 or later
* Titanium SDK 1.8.2 or later

The Android build uses a file named `build.properties` to determine the location of the Titanium and Android SDKs.  Create this file in the `ti_touchdb/mobile/android` directory and set the following properties appropriately for your system:

    titanium.platform=/Users/myusername/Library/Application Support/Titanium/mobilesdk/osx/1.8.2/android
    android.platform=/usr/local/Cellar/android-sdk/r17/platforms/android-8
    google.apis=/usr/local/Cellar/android-sdk/r17/add-ons/addon-google_apis-google_inc_-8

The example above shows where the Android SDK and Google APIs will be if you used Homebrew to install them on an OSX system.

To build the module, run `ant dist`.  The module will be located in the `dist` directory.