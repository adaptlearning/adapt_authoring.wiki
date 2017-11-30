Due to the modular approach we've taken for the architecture of the client application, we make heavy use of the [observer  code design pattern](https://en.wikipedia.org/wiki/Observer_pattern), and use events to keep the various parts of the application updated.

Additionally, our chosen framework for structuring the client application ([Backbone.js](http://backbonejs.org/)) has very good support for an event-driven approach.

## Backbone built-in events

Backbone supports a wide variety of different events which we make use of extensively throughout the application. Please see the Backbone.js documentation for more information:
- [Events](http://backbonejs.org/#Events)
- [List of built-in events](http://backbonejs.org/#Events-catalog)

## Adapt built-in events

In addition to the Backbone events, we've added many events which we use throughout the application, and can be listened to by any plugin code.

We also allows modules to plug in to events through events triggered by core views, models and collections. These events can be listened to by using the following syntax:

````
Origin.on('origin:dataReady', function() {
  // Triggered when everything is loaded
});
````

### Core Events
See below for a list of core events, and what they signal.

#### Origin events

- **`origin`**: the app's data has been loaded, and is about to initialise
- **`origin:initialize`**: the app has initialised 
- **`origin:showLoading`**
- **`origin:hideLoading`**
- **`origin:sessionStarted`**
- **`remove:views`**

#### Window events
We've also included some of the Window object's events for ease of use:

- **`key:down`**
- **`window:resize`**
- **`window:focus`**
- **`blur`**

#### Misc events

- **`constants:loaded`**
- **`l10n:loaded`**
- **`location:change`**
- **`router:MODULE:LOCATION1:LOCATION2:LOCATION3:LOCATION4`**
- **`contentCollection:dataLoaded`**
- **`VIEW:preRender`**
- **`VIEW:postRender`**



