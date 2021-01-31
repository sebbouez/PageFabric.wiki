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
[TryImportAssetsAsync(array)](#tryimportassetsasyncarray-method) | Tries to import assets in the current Website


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



## TryImportAssetsAsync(array) Method
Tries to import assets in the current Website assets collection on the local PC.  
All the given urls must start with "https://". If any of them doesn't start with "https://" the method will throw an error.  

**Availability**  
`2021.2` and above.

**Arguments**
* `array` The list of image Urls you want to import in the current website assets collection

**Returns**
* `bool` The result of the import operation. `true` if the user accepts and downloads all the given urls, `false` if the user refuses to download the given urls.

**User experience**  
A dialog will appear to ask the user to accept to download the given images.  
To ensure a good user experience, provide all the images you plan to import at the first call of the method. Avoid making a loop and calling the method multiple times because the user will see the dialog on each call, and it will be very annoying. 

**Example**  

```js
// prepare a list of images to download
let images = new Array();
images.push("https://support.content.office.net/fr-fr/media/556c595d-0693-4878-8dbb-dbace2dae315.png");
images.push("https://docs.microsoft.com/fr-fr/windows/whats-new/images/hyper-v.png");
images.push("https://support.content.office.net/fr-fr/media/4a39fe98-417e-471f-9445-39d5488e4c1e.png");

// call the method and give the array as parameter
PageFabric.WebSite.TryImportAssetsAsync(images).then(function(r) {
    if (r == true) {
        // the user has downloaded all the images, you can continue your code here
    } else {
        // the user has refused to download the images.
    }
}, function(r) {
    // manage the error
});
```

**Exceptions**  
* `NotAuthorizedProtocolError` Will occur if any of the given urls doesn't start with "https://".
* `NoWebSiteOpenedError` Will occur if the method is called and no website is currently opened in PageFabric.