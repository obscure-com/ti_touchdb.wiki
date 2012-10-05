TouchBooksAlloy Tutorial
========================

The TouchBooksAlloy sample app shows how easy it is to build a cross-platform, sync-enabled
application with Alloy and TiTouchDB.

Database Design
---------------

In this tutorial, we will be building a mobile app that stores information about books, so it
seems fairly straightforward that our database will contain "book" documents.  Here's an example
of what such a document would look like:

```javascript
{
   "isbn": "9780596155896",
   "title": "CouchDB: The Definitive Guide",
   "author": "J. Chris Anderson",
   "copyright": [2010,9]
}
```

This is obviously a simplification of the metadata about a book -- for example, the structure implies
that a book only has one author -- but it will do for the tutorial.  One item to note is that the
copyright date is expressed as an array containing the year, month, and day of copyright.  JSON
doesn't have an intrinsic type of dates and most often I would recommend storing seconds since the
epoch for date values.  Many books do not provide full copyright dates, however, so by using the
array format we can store the parts of the date that we have and ignore the ones we don't.

Project Setup
-------------

**TODO** Elaborate on these steps

1. Create a new Titanium Mobile Project in Studio using the Default Project template for ios and android.
2. Open a terminal window, cd to the project directory, and run "alloy new ."
3. Copy the titouchdb zip files to the project directory
4. "alloy run" to unpack all of the modules.
5. Edit tiapp.xml and add the titouchdb module.
6. mkdir app/lib/alloy/sync and place the `titouchdb.js` file from alloy-ti_touchdb in that directory.

The app will have three screens:

* a list of books which can be grouped by author or title.
* a screen for entering a new book
* a screen for editing an existing book

App Initialization
------------------

One of the first things we want to do when the app is launched is to make sure we have an existing
TouchDB database for storing books.  In alloy, the `app/alloy.js` file is used to perform pre-UI
initialization like this.  Create that file in Studio and add the following code:

```javascript
var server = require('com.obscure.titouchdb'),
    db = server.databaseNamed(Alloy.CFG.books_db_name);
    
db.ensureCreated();
```

This code loads up the TiTouchDB module and makes sure that the database named "books" has been
created.  You can see that we're being good citizens and are using the Alloy configuration
system (`Alloy.CFG`) to specify the name of our database.  Edit `app/config.json` and add
the database name to the "global" section as follows:

```javascript
"global": {
  "books_db_name": "books"
}, 
```

We will be adding configuration parameters to this file as the project progresses.

Later on in this tutorial, we're going add some code to `app/alloy.js` which will load up
the [views](http://guide.couchdb.org/draft/views.html) that we will be using to fetch data.  For now,
let's get started on some UI.

Book List Screen
----------------

The Book List is the first screen that the user will see when the app starts.  It will consist of a
sectioned table view listing all of the books in the database and a table header containing a control
to switch between two grouping and sorting methods, author and by copyright year.

Alloy has already created a placeholder screen in the app named "index".  We're going to edit the 
generated files to create the book list screen, starting with the view file.  Open the file named
`app/views/index.xml` in Titanium Studio and replace the generated contents with the following markup:

```xml
<Alloy>
  <Window id="main" platform="ios">
    <NavigationGroup id="nav">
      <Window class="booklist" title="Books" onOpen="loadBookList">
        <View id="header">
          <TabbedBar onClick="changeGrouping">
            <Labels>
              <Label>Author</Label>
              <Label>Copyright</Label>
            </Labels>
          </TabbedBar>
        </View>
        <TableView id="tableView"/>
      </Window>
    </NavigationGroup>
  </Window>
  <Window id="main" class="booklist" title="Books" platform="android" onOpen="loadBookList">
    <View id="header">
      <Switch id="authorSwitch" titleOn="Author" titleOff="Author" onClick="changeGrouping"/>
      <Switch id="copyrightSwitch" titleOn="Copyright" titleOff="Copyright" onClick="changeGrouping"/>
    </View>
    <TableView id="tableView"/>
  </Window>
</Alloy>
```

In this view file, we declare two different root windows: one for iOS that has a navigation controller
and a plain window for Android.  The Alloy build process will automatically select the correct window
to use based on the platform being built and will ignore the other one.  In each window, we define a
header view to hold the table grouping controls and the table view itself (we don't use the `headerView`
property of TableView due to [this bug](http://jira.appcelerator.org/browse/TIMOB-11232)).

There are a few styles that we need to apply to the view in order to get everything laid out the way
we want.  Open `app/styles/index.tss` and replace the contents with the following styles:

```css
"#main": {
  backgroundColor: 'white',
  fullscreen: true
},

".booklist": {
  layout: 'vertical'
},

"#header": {
  height: '48dp',
  backgroundColor: 'white',
},

"TableView": {
  height: Ti.UI.Fill
},

"TabbedBar[platform=ios]": {
  bottom: '6dp',
  height: Ti.UI.SIZE,
  width: Ti.UI.SIZE,
  style: Ti.UI.iPhone.SystemButtonStyle.BAR,
},

"Switch[platform=android]": {
  style: Ti.UI.Android.SWITCH_STYLE_TOGGLEBUTTON
},

"#authorSwitch": {
  left: '10%',
  width: '35%',
},

"#copyrightSwitch": {
  right: '10%',
  width: '35%',
}
```

Now that we have a view, let's edit the associated controller and add code to open up the window and
handle the events we declared in the view.  Open `app/controller/index.js` and replace the
contents with the following code:

```javascript
function loadBookList(e) {
  // TODO
}

function changeGrouping(e) {
  // TODO 
}

Ti.App.addEventListener('books:show_book', function(e) {
  
});

Ti.App.addEventListener('books:edit_book', function(e) {
  
}); 

Ti.App.addEventListener('books:create_book', function(e) {
  
}); 

$.main.open();
```

Right now, there isn't much to look at.  Once we have defined our models, we can implement
`loadBookList()` and `changeGrouping()`.  The event handlers will be implemented when we
create the UI for viewing and editing a book. This is enough code to build and run the app,
however; in a Terminal window, cd to the project directory  and run `alloy run` (iOS)
or `alloy run . android` (Android).  If you are testing on Android, open a new Terminal window and run `titanium emulator --platform=android` in the project directory to start the emulator (see [TIMOB-10072](http://jira.appcelerator.org/browse/TIMOB-10072) for a workaround if the emulator won't run).
Here's what you should see:

![iOS book list screen](images/image1_ios.png) ![Android book list screen](images/image1_android.png)

