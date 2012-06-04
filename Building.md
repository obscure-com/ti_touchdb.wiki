Remember that if you build the module from source, you must remove the build directories of any projects that use the module and rebuild those projects!

## iOS

Requirements:

* Xcode 4.2.x or later.
* Titanium SDK 1.8.2 or later

TiTouchDB includes TouchDB and CouchCocoa as submodules, and both of these project have submodules of their own.  Here's how you get the code and set up the whole sub-sub-module tree properly:

1. Clone the source code using `git clone git@github.com:pegli/ti_touchdb.git`
1. cd to the folder you cloned into (`ti_touchdb`, if you used the command in the previous step), and run `git submodule init`, then `git submodule update`.
1. cd to `mobile/ios/vendor/TouchDB-iOS` and run `git submodule init && git submodule update`
1. cd `../CouchCocoa` and run `git submodule init && git submodule update`
1. cd `../..` and edit `titanium.xcconfig`:
  * Ensure that the TITANIUM_HOME variable file points to your Titanium SDK installation (default is `$(HOME)/Library/Application Support/Titanium`).
  * Ensure that the TITANIUM_SDK_VERSION is set to an installed SDK.
1. There is a [bug](https://jira.appcelerator.org/browse/TIMOB-8381) in the Titanium SDK versions 2.0.1 and earlier where the `ENSURE_ARG_OR_NIL_AT_INDEX` macro does not properly convert an argument of type NSNull to nil.  Edit `TiBase.h` in your Titanium SDK and replace the implementation of that macro (near line 130) with the following:

~~~
#define ENSURE_ARG_OR_NIL_AT_INDEX(out,args,index,type) \
if (args==nil || args==[NSNull null]) \
{ \
out = nil; \
} \
else if ([args isKindOfClass:[NSArray class]]) { \
if ([args count]>index) {\
out = [args objectAtIndex:index]; \
}\
else { \
out = nil; \
} \
if ([out isKindOfClass:[NSNull class]]) { \
out = nil;\
}\
if (out && ![out isKindOfClass:[type class]]) { \
[self throwException:TiExceptionInvalidType subreason:[NSString stringWithFormat:@"expected: %@, was: %@",[type class],[out class]] location:CODELOCATION]; \
} \
} \
~~~

Build the module with `./build.py` and copy the module file to `$TITANIUM_HOME`.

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