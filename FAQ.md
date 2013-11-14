## How do I install the module?

The [Home page](https://github.com/pegli/ti_touchdb/wiki) of the wiki contains download
links and basic instructions for installing the module.

## Oh noes!  SystemExit: 65 when I try to build my project!

The "SystemExit: 65" error means that your Titanium project ran into a problem when trying to run the `xcodebuild` command.  The actual build problem can be found near the end of the `build/iphone/build/build.log` file under your project home directory.  In the current version of the module, the most common problem is one or more linker errors that reference "armv6".  If you get that error, verify that you changed your Titanium SDK project templates like it said to do on the [usage instructions](https://github.com/pegli/ti_touchdb/wiki)?

## "Module not found: com.obscure.titouchdb"

If you installed the module properly and still get this error, clean and rebuild your project.

