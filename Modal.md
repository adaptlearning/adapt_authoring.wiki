# Description

If a plugin needs a popup modal then the Modal module is the way to go. It provides a popup wrapper around custom views with a top toolbar with a "Done" and "Cancel" button.

# API

#### Origin.trigger('modal:open', view, options, context);

This will trigger a new Modal popup. The view argument should be the view you want to display inside the Modal wrapper. The options object can take the following key/value pairs:

title: String // Title to be displayed in the top modal bar

body: String // Instruction text to be display beneath the top toolbar but above the custom view

_shouldShowCancelButton: Boolean // Default true

_shouldShowDoneButton: Boolean // Default true

_shouldDisableCancelButton: Boolean // Default false

_shouldDisableDoneButton: Boolean // Default false

onCancel: Function // Callback on cancel button clicked

onUpdate: Function // Callback on update button clicked

These arguments also get passed into the view which can enable passing of models or collections in the standard way Backbone allows.