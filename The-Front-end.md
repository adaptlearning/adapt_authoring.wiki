# How the front-end is structured

The main source for the front-end app is contained in `frontend/src/core/`. The front-end is built on top of [BackboneJS](http://backbonejs.org), an MV* web application framework which is **awesome**. Some knowledge of how BackboneJS works will be very helpful in understanding the layout of the frontend app.

> app

The key modules for the front-end app are defined here, including bootstrapping of [RequireJS](http://requirejs.org/) and the _Origin_ object (defined in `origin.js`), which extends the Backbone.Events prototype. 

Within this directory, you will find `views/originView.js`, which is the base view for all other modules defined in the app. _OriginView_ handles a bunch of common tasks and simplifies the process of creating and adding new views.

To keep things neat and tidy, the core app directory and all modules are structured so that it's easy to locate the important components:

````
<moduleName>/
  moduleName.js
    // this is where you define your module's behaviour and 
    // instantiate your views
  assets/
    // any graphics required by the module here
  collections/
    // Your Backbone.Collection objects here
  less/
    // .less files here
  models/
    // Your Backbone.Model objects here
  templates/
    // HandlebarsJS templates here
  views/
   // all your lovely OriginView subclasses here
````

The structure of the `app` directory is followed throughout the submodules.

> assetManagement

> dashboard

> editingOverlay

> editor

> globalMenu

> libraries

> location

> navigation

> notify

> pluginManagement

> project

> sidebar

> user