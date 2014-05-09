## Description

The Context Menu module enables the user to access commands on an object, by clicking the 'cog' icon.

## API

``Origin.contextMenu.addItem([contextMenuType], [options])`` - Adds an item to the Context Menu. The options argument can either be an object or an array of objects to set multiple Context Menu items.

When a Context Menu item is clicked it triggers an event with this syntax:

``"contextMenu:[page]:[callbackEvent]"``

So a Context Menu item on a block with a ``callbackEvent`` of 'delete' would trigger the following, passing out the view as an argument:

``Adapt.trigger('contextMenu:block:delete', [view]);``

The context menu items can specify on which object they would like appear, these are listed below:

``course``

``menu``

``page``

``article``

``block``

``component``

### Add an item to the Context Menu
```
// Add edit item to Context Menu on an article

// Set options object
var options = {
    "text": "Edit",
    "callbackEvent": "edit"
};
// Add item to contextMenu
Origin.contextMenu.addItem('article', options);
```

### Add multiple items to the Context Menu
```
// To add multiple items pass in an array of objects to the options argument
var multipleItems = [
    {
        "text": "Edit",
        "callbackEvent": "edit"
    },
    {
        "text": "Delete",
        "callbackEvent": "delete"
    }
];

// Add items to Context Menu
Origin.contextMenu.addItem('component', multipleItems);
```

### Show ContextMenu

To show the Context Menu trigger the following:

``Adapt.trigger('contextMenu:block:open', [view]);`` - By passing in the view as an argument the Context Menu is able to affect the correct view and model.