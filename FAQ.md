## How do I install the module?

Download the latest module builds from the Releases section of the project, then follow the instructions on the [Home page](https://github.com/pegli/ti_touchdb/wiki) of the wiki.

## Doesn't Couchbase already provide a Titanium module?

Yes, that module can be found [here](https://github.com/couchbaselabs/couchbase-lite-titanium).  The two projects are completely independent, though they share a common goal of making it easy to use Couchbase Mobile in Titanium apps.

## Oh noes!  SystemExit: 65 when I try to build my project!

The "SystemExit: 65" error means that your Titanium project ran into a problem when trying to run the `xcodebuild` command.  The actual build problem can be found near the end of the `build/iphone/build/build.log` file under your project home directory.  In the current version of the module, the most common problem is one or more linker errors that reference "armv6".  If you get that error, verify that you changed your Titanium SDK project templates like it said to do on the [usage instructions](https://github.com/pegli/ti_touchdb/wiki)?

## "Module not found: com.obscure.titouchdb"

If you installed the module properly and still get this error, clean and rebuild your project.

## Can I bundle a preloaded database with my app?

Yes, this is supported by TouchDB, the library which is wrapped by this module.  The instructions
for creating a predefined database for a native TouchDB project are here:

https://github.com/couchbaselabs/TouchDB-iOS/wiki/Pre-Installing-Databases

The idea is the same for Titanium projects -- you use the simulator to create TouchDB database files and include the prebuilt database files in the app's resources directory.  The first time the app launches, the prebuilt files are copied from the resources directory to the application support directory (on iOS) where they can be used by the module.

Here's an example of how to install a prebuilt database file named "elements":

```javascript
var titouchdb = require('com.obscure.titouchdb'), manager = titouchdb.databaseManager;

var db;
var basedir = Ti.Filesystem.getFile(Ti.Filesystem.resourcesDirectory, 'assets', 'prebuilt_db').path;
var dbfile = [basedir, 'elements.cblite'].join(Ti.Filesystem.separator);
var attdir = [basedir, 'elements attachments'].join(Ti.Filesystem.separator);
if (manager.replaceDatabase('elements', dbfile, attdir)) {
  db = manager.getExistingDatabase('elements');
}
else {
  throw new Exception('could not install elements database');
}
```

## How to I provide authentication credentials when replicating to and from a CouchDB server?

Starting with version 1.0, use the `setCredentials()` method of the replication as follows:

```javascript
var pull = db.createPullReplication('myfunkycouchdb.iriscouch.com/music');
pull.setCredentials({ user: 'scott', pass: 'tiger' });
```

HTTP Basic authentication is also supported by adding the username and password to the replication URL:

    var pullReplication = db.pullFromURL('http://scott:tiger@myfunkycouchdb.iriscouch.com/music');

For security reasons, you should use HTTPS for authenticated replication if you server supports it.