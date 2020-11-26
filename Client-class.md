**Usage**: PageFabric.Client  

* [Properties](#properties)
* [Events](#events)
* [Methods](#methods)

## Properties

Name | Type | Description
------------ | ------------- | -------------
[SiteSettings](#sitesettings-property) | SiteSettings class | Provides methods to store information in the website settings
[UserSettings](#usersettings-property) | UserSettings class | Provides methods to store information in the user profile

### SiteSettings Property
Provides methods to store information in the website settings  
**Type**: SiteSettings class

### UserSettings Property
Provides methods to store information in the user profile  
**Type**: UserSettings class

## Events

Name | Description
------------ | -------------
[Activated](#activated-event) | Will occur when the user activates your extension in the UI (your extension becomes active/visible)
[ContextChanged](#contextchanged-event) | Will occur when the user opens or switches to another document

### Activated Event
Will occur when the user activates your extension in the UI (your extension becomes active/visible).  
The event won't fire when the extension is launched for the first time. It will only happen when the extension was launched and not currently active.

**Arguments**  
* None

**Example**  

``` js
PageFabric.Client.Activated(function() {
    // what to do when your extension becomes visible in the UI
});
```


### ContextChanged Event
Occurs when the user opens or switches to another document. Use it if you must refresh your extension when active document has changed. The event will fire even if your extension is not currently active (the tab may not be active in the UI).

**Arguments** 
* (page): The new context

**Example**
``` js
PageFabric.Client.ContextChanged(function(data) {
    // what to do when the user has loaded another page in its workspace
});
```