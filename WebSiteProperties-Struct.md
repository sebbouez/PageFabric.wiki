Represents the properties of a WebSite in PageFabric.

# Properties

Name | Type | Description
------------ | ------------- | -------------
[Theme](#theme-property) | string | The base theme that the WebSite is using

## Theme Property
The base theme that the WebSite is using. This property is read only.    
**Type**: string (Possible values `fabric`, `fluent`, `material`)  
**Example**
```js
let siteProperties = await PageFabric.WebSite.GetPropertiesAsync();
if (siteProperties != null)
{
    let theme = siteProperties.Theme;
}
```
