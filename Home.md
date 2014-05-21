To learn more about Couchbase Lite, the underlying implementation of this module, see the [Couchbase Lite Wiki](https://github.com/couchbase/couchbase-lite-ios/wiki).  See the [Building](https://github.com/pegli/ti_touchdb/wiki/Building) page for information on how to build the module from source.

Download the prebuilt module here:

* [iOS (version 1.0-beta)](https://pegli.github.s3.amazonaws.com/com.obscure.titouchdb-iphone-1.0-beta.zip)
* [Android (version 0.9)](https://pegli.github.s3.amazonaws.com/com.obscure.titouchdb-android-0.9.zip)

Want documentation?  We has some:

* The [API documentation](/pegli/ti_touchdb/blob/master/mobile/noarch/documentation/index.md) lists
  all of the objects, properties, methods, and events provided by the TiTouchDB module.
* Every project needs a [FAQ](https://github.com/pegli/ti_touchdb/wiki/FAQ)
* We have some sample apps:
    * [TouchBooks](/pegli/ti_touchdb/tree/master/samples/TouchBooks) is an adaptation of Apple's classic
      [CoreDataBooks](https://developer.apple.com/LIBRARY/IOS/samplecode/CoreDataBooks/Introduction/Intro.html)
      example.
    * [TouchBooksAlloy](/pegli/ti_touchdb/tree/master/samples/TouchBooksAlloy) is the same app
      built with [Alloy](http://www.appcelerator.com/platform/alloy/) and is the current "gold standard"
      among the examples.
    * [CannedDatabase](/pegli/ti_touchdb/tree/master/samples/CannedDatabase) shows how to install a
      prepopulated database in your app.
* I've written a step-by-step tutorial for using [TiTouchDB and Alloy](https://github.com/pegli/ti_touchdb/wiki/Alloy-and-TouchDB-Tutorial)

## iOS Usage

TiTouchDB will only run on iOS 5.0 or later.  By default, Titanium applications are configured with a minimum required OS version of 4.0.  With earlier versions of the Titanium SDK, you could open the generated Xcode project file and change the deployment target version to 5.0, but more recent (2.1.x) versions of the SDK, that file gets overwritten on each build.  There is an [open bug](https://jira.appcelerator.org/browse/TIMOB-10366) that promises a fix for this soon.  In the meantime, you will need to edit the project file templates in your SDK directory to do the following:

* change all instances of `IPHONEOS_DEPLOYMENT_TARGET = 4.0;` to `IPHONEOS_DEPLOYMENT_TARGET = 5.0;`
* remove all references to `armv6`

The file templates are:
```
iphone/iphone/Titanium.xcodeproj/project.pbxproj
module/iphone/templates/___PROJECTNAME___.xcodeproj/project.pbxproj
```

*IMPORTANT NOTE*: obviously, this will affect all the projects you build with the modified SDK.  You might consider copying your current SDK file and modifying the copy.

As of version 1.0, the module no longer includes the Couchbase Mobile library.  You need to download the release package from the Couchbase Mobile developer site and install the libraries as follows:

1. Get either the Enterprise Edition or Community Edition of Couchbase Mobile for iOS [here](http://www.couchbase.com/download#cb-mobile).  As of this writing, the packages are identical.
1. The downloaded ZIP file should have been unpacked in your Downloads folder as `couchbase-lite-ios-community-1.0.0` (version number will vary, of course).
1. Copy `CouchbaseLite.framework` and `CouchbaseLiteListener.framework` to `$HOME/Library/Frameworks`.

Once you have the minimum SDK set and the Couchbase Lite framework packages installed, download the module ZIP file from Amazon S3 using the links on the main page of this Github project and install according to the [instructions from Appcelerator](http://docs.appcelerator.com/titanium/3.0/#!/guide/Using_a_Module).  Edit `tiapp.xml` to add the module declaration to the `modules` section:

    <modules>
        <module platform="iphone">com.obscure.titouchdb</module>
    </modules>

If you're using Titanium Studio, you can edit tiapp.xml and add the module from the fancy GUI.

# Android usage

Copy the module ZIP file to either the project root directory (the same directory as tiapp.xml) or your Titanium installation.  Build your project to expand the module archive.  Edit `tiapp.xml` and add the module to the `modules` section:

    <modules>
        <module platform="android">com.obscure.titouchdb</module>
    </modules>