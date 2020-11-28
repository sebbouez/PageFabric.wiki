**Usage**: PageFabric.WebSite  

* [Events](#events)
* [Methods](#methods)

# Events

Name | Description
------------ | -------------
[Loaded](#loaded-event) | Will occur when the user loads a WebSite in PageFabric (File > Open)



## Loaded Event
Will occur when the user loads a Website in PageFabric (File > Open).

**Arguments**  
* [`WebSiteProperties`](WebSiteProperties-Struct) The WebSite properties. It cannot be null.

**Example**  

``` js
PageFabric.WebSite.Loaded(function(r) {
    // what to do when the user opens a WebSite in PageFabric
});
```



# Methods

Name | Description
------------ | -------------
[GetPropertiesAsync()](#getpropertiesasync-method) | Returns the WebSite properties



## GetPropertiesAsync() Method
Returns the WebSite properties.

**Arguments**
* None

**Returns**
* [`WebSiteProperties`](WebSiteProperties-Struct) The WebSite properties. It can be null it there is no WebSite currently loaded.

**Example**
``` js
let siteProperties = await PageFabric.WebSite.GetPropertiesAsync();
if (siteProperties != null) {
    document.getElementById("myDiv").innerText = "You are using the theme " + siteProperties.Theme;
}
```