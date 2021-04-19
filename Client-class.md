**Usage**: PageFabric.Client  

* [Properties](#properties)
* [Events](#events)
* [Methods](#methods)

# Properties

Name | Type | Description
------------ | ------------- | -------------
[AppVersion](#appversion-property) | string | The PageFabric application version number
[SiteSettings](#sitesettings-property) | SiteSettings class | Provides methods to store information in the website settings
[UILanguage](#uilanguage-property) | string | The PageFabric application UI language code
[UserSettings](#usersettings-property) | UserSettings class | Provides methods to store information in the user profile
Workspace | Workspace class | Provides methods to work with the UI workspace


## AppVersion Property
The PageFabric application version number. This property is read only.    
**Type**: string  
**Example**
```js
let appVersion = PageFabric.Client.AppVersion;
document.write("Hello from PageFabric V" + appVersion);
```


## SiteSettings Property
Provides methods to store information in the website settings  
**Type**: SiteSettings class



## UILanguage Property
The PageFabric application UI language code. The UI language is set from the Windows user language setting. If Windows is set to French, PageFabric will be in French, otherwise, PageFabric will be displayed in English. This property is read only.    
**Type**: string (2 characters)
* "en" for English version
* "fr" for French version  

**Example**
```js
let lang = PageFabric.Client.UILanguage;
if (lang == "en") {
    document.write("Hello");
}
if (lang == "fr") {
    document.write("Bonjour");
}
```



## UserSettings Property
Provides methods to store information in the user profile  
**Type**: UserSettings class

# Events

Name | Description
------------ | -------------
[Activated](#activated-event) | Will occur when the user activates your extension in the UI (your extension becomes active/visible)
[ContextChanged](#contextchanged-event) | Will occur when the user opens or switches to another document
[HookActivated](#hookactivated-event) | Will occur when the user activates your extension via a hook (see [Hooks](Hooks-for-task-pane-extensions))

## Activated Event
Will occur when the user activates your extension in the UI (your extension becomes active/visible).  
The event won't fire when the extension is launched for the first time. It will only happen when the extension was already launched but not currently active.

**Arguments**  
* None

**Example**  

``` js
PageFabric.Client.Activated(function() {
    // what to do when your extension becomes visible in the UI
});
```


## ContextChanged Event
Occurs when the user opens or switches to another document. Use it if you must refresh your extension when active document has changed. The event will fire even if your extension is not currently active (the tab may not be active in the UI).

**Arguments** 
* [`DocumentProperties`](DocumentProperties-Struct) The new context. Is there is no page opened or if the current tab in the workspace is a tool window (Website publication, Help...) the result is null.

**Example**
``` js
PageFabric.Client.ContextChanged(function(data) {
    // what to do when the user has loaded another page in its workspace
});
```


## HookActivated Event
Will occur when the user activates your extension via a hook.

**Availability**  
`2021.5` and above.

**Arguments**  
* `string` The hook code that raised the event.

**Example**  

``` js
PageFabric.Document.HookActivated(function(code) {
    // make a switch on the "code" argument
});
```


# Methods

Name | Description
------------ | -------------
[GetApplicationVersionAsync()](#getapplicationversionasync-method) | Returns the application version number

## GetApplicationVersionAsync() Method
Returns the application version number.

**Arguments**
* None

**Returns**
* `string` The application version number. It looks like: 2020.11.01.0

**Example**
``` js
// as the method is Async, you have to wait for the result using "await"
let appVersion = await PageFabric.Client.GetApplicationVersionAsync();
document.getElementById("myDiv").innerText = "You are using PageFabric V." + appVersion;
```