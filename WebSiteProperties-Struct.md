Represents the properties of a WebSite in PageFabric.

# Properties

Name | Type | Description
------------ | ------------- | -------------
[BaseUrl](#baseurl-property) | string | The base URL of the current Website
[InternalId](#internalid-property) | string | The internal Id of the current Website
[Palette](#palette-property) | [SitePalette struct](SitePalette-Struct) | The current WebSite color palette
[Theme](#theme-property) | string | The base theme that the WebSite is using




## BaseUrl Property
The base URL of the current Website, for example "https://getpagefabric.com". This value is provided by the user when he creates the Website in PageFabric. The value can be empty if the user creates prototype and doesn't want to push the Website to production. This property is read only.    

**Availability**  
`2021.2` and above.  

**Type**: string

**Example**  
```js
let siteProperties = await PageFabric.WebSite.GetPropertiesAsync();
if (siteProperties != null)
{
    let currentWebsiteUrl = siteProperties.BaseUrl;
}
```



## InternalId Property
The unique identifier of the current Website. You can use it to store data in your database for a specific Website. This property is read only.    

**Availability**  
`2021.2` and above.  

**Type**: string (length: 74 char)

**Example**  
```js
let siteProperties = await PageFabric.WebSite.GetPropertiesAsync();
if (siteProperties != null)
{
    let currentWebsiteId = siteProperties.InternalId;
    // will return something like "db3412db-fff1-491d-bee3-a26f69658056-5b5d6fc6-8d73-435c-8df0-66f7c4a76e78"
    // then you can use this Id get data for this website from your database
}
```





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

**Type**: string (Values "fabric", "fluent", "material)  

**Example**  
```js
let siteProperties = await PageFabric.WebSite.GetPropertiesAsync();
if (siteProperties != null)
{
    let theme = siteProperties.Theme;
}
```
