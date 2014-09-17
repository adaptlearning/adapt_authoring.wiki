# How the frontend is stuctured

The main source for the frontend app is contained in `frontend/src/core/`. The frontend is build on top of [BackboneJS](http://backbonejs.org), an MV* web application framework which is **awesome**. Some knowledge of how BackboneJS works will be very helpful in understanding the layout of the frontend app.

> app

The key modules for the frontend app are defined here, including set-up for [RequireJS](http://requirejs.org/) (handled in `app.js`), and the Origin object, which is an extension of the Backbone.Events prototype (defined in `origin.js`). 

Within this directory, you will find `views/originView.js`, which is the base view for all other modules defined in the app. OriginView handles a bunch of common tasks and simplifies the process of creating and adding new views.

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