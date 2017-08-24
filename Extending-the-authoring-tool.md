We've designed the authoring tool as a modular system, so extending it with your own functionality is easy.

## Writing a plugin
The recommended way to add something new to the authoring tool is to write a new plugin. To do this, follow the below steps.  

1. Create new folder for your plugin in `/frontend/src/plugins/`
1. Create an `index.js` file in root of your new plugin folder
1. Load the index file in loadAddOns function in `/frontend/src/core/app.js`
1. Write code!

### Tips

- Add your view to Origin.contentPane
- Listen to origin:dataReady
- If you need editor data, use EditorDataLoader.waitForLoad
- Use localised strings with Origin.l10n.t
