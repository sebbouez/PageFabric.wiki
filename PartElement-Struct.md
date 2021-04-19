Represents a Part on the page.

* [Properties](#properties)

# Properties

Name | Type | Description
------------ | ------------- | -------------
[CanRemove](#canremove-property) | bool | Defines if the Part can be removed from the page
[Content](#content-property) | string | The innerHTML of the Part
[InternalId](#internalid-property) | string | The internal ID of the Part
[IsContainer](#iscontainer-property) | bool | Defines if the Part can contain children (Boxes, Cards container...)
[Text](#text-property) | string | The innerText of the Part
[UserFriendlyName](#userfriendlyname-property) | string | The friendly name of the Part in PageFabric UI



## CanRemove Property
Defines if the Part can be removed from the page. It will return false for page root elements such as Main, Header, Footer. This property is read only.    

**Type**: bool  

**Example**
```js
PageFabric.Document.SelectionChanged(function(data) {
    if (data != null) { 
        if (data.CanRemove){
            // some code
        }
    }
});
```




## Content Property
The innerHTML of the Part. This property is read only.  
  
**Type**: string  

**Example**
```js
PageFabric.Document.SelectionChanged(function(data) {
    if (data != null) { 
        let html = data.Content;
    }
});
```



## InternalId Property
The internal ID of the Part. Use this ID to interact with it. This property is read only.    

**Type**: string  

**Example**

```js
PageFabric.Document.SelectionChanged(function(data) {
    if (data != null) { 
        let partId = data.InternalId;
    }
});
```


## IsContainer Property
Defines if the Part can contain children. It will return true for Parts that accept children, such as Boxes or Cards containers. This property is read only.    

**Type**: bool  

**Example**
```js
PageFabric.Document.SelectionChanged(function(data) {
    if (data != null) { 
        if (data.IsContainer) {
            // some code
        }
    }
});
```


## Text Property
The innerText of the Part. This property is read only.  

**Availability**  
`2021.5` and above.  
   
**Type**: string  

**Example**
```js
PageFabric.Document.SelectionChanged(function(data) {
    if (data != null) { 
        let text = data.Text;
    }
});
```



## UserFriendlyName Property
The friendly name of the Part in PageFabric UI. The value is a localized string using the PageFabric UI language, see [PageFabric.Client.UILanguage](Client-class#uilanguage-property). This property is read only.    

**Type**: string

**Example**
```js
PageFabric.Document.SelectionChanged(function(data) {
    if (data != null) { 
        let infoText = "You selected a '" + data.UserFriendlyName + "'";
    }
});
```