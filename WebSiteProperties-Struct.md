Represents the properties of a WebSite in PageFabric.

# Properties

Name | Type | Description
------------ | ------------- | -------------
[Palette](#palette-property) | [SitePalette struct](SitePalette-Struct) | The current WebSite color palette
[Theme](#theme-property) | string | The base theme that the WebSite is using



## Palette Property
The color palette used by the current WebSite. This property is read only.    

**Availability**  
`2021.1` and above.  

**Type**  
* [SitePalette](SitePalette-Struct)  

**Example**  
```js
let siteProperties = await PageFabric.WebSite.GetPropertiesAsync();
if (siteProperties != null)
{
    let primaryColor = siteProperties.Palette.themePrimary;
    // will return an hexa color such as #0078d4
}
```



## Theme Property
The base theme that the WebSite is using. This property is read only.    

**Type**
* string (Values `fabric`, `fluent`, `material`)  

**Example**  
```js
let siteProperties = await PageFabric.WebSite.GetPropertiesAsync();
if (siteProperties != null)
{
    let theme = siteProperties.Theme;
}
```
