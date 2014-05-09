## Description

The Global Menu module enables plugins or core to add items to the global menu drop down to the top left of the authoring tool.

## API

``Origin.globalMenu.addItem([itemObject])`` - Adds an item to the global menu.

``Origin.globalMenu.addSubItem([subItemObject])`` - Adds a sub item to the global menu.

To add an item to the menu, pass in an itemObject like this:

```
var itemObject = {
    "text": "Editor",
    "icon": "",
    "callbackEvent": "editor:open"
};

Origin.globalMenu.addItem(itemObject);
```

To add a sub item to a menu item, pass in an subItemObject like this:

```
var subItemObject = {
    "parent": "Editor"
    "text": "",
    "icon": "",
    "callbackEvent": "editor:open"
};

Origin.globalMenu.addItem(itemObject);
```