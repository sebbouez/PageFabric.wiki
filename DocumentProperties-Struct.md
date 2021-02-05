Represents the properties of a document in PageFabric (a page in a Website).

# Properties

Name | Type | Description
------------ | ------------- | -------------
[Description](#description-property) | string | The Description META provided for the current document
[FileName](#filename-property) | string | The physical name of the current document
[Keywords](#keywords-property) | string | The Keywords META provided for the current document
[Language](#language-property) | string | The language of the current document
[PublishedUrl](#publishedurl-property) | string | The URL of the page once it is published
[Title](#title-property) | string | The Title META provided for the current document

## Description Property
The Description META provided for the current document. This property is read only.    

**Type**: string  

**Example**
```js
let docProperties = await PageFabric.Document.GetPropertiesAsync();
if (docProperties != null)
{
    let pageDescription = docProperties.Description;
}
```



## FileName Property
The physical name for the file on the disc (without the path). This property is read only.    

**Availability**  
`2021.2` and above.

**Type**: string  

**Example**
```js
let docProperties = await PageFabric.Document.GetPropertiesAsync();
if (docProperties != null)
{
    let fileName = docProperties.FileName;
    // returns something like "mypage.page"
}
```




## Keywords Property
The Keywords META provided for the current document. This property is read only.    

**Type**: string  

**Example**
```js
let docProperties = await PageFabric.Document.GetPropertiesAsync();
if (docProperties != null)
{
    let pageKeywords = docProperties.Keywords;
}
```


## Language Property
The Language of the current document. This property is read only.    

**Type**: string (2 or 5 characters depending on the user choice)  

**Example**
```js
let docProperties = await PageFabric.Document.GetPropertiesAsync();
if (docProperties != null)
{
    let pageLanguage = docProperties.Language;
    // value looks like "en" or "en-us"
    // it depends on what the user selected when he created his Website in PageFabric
}
```



## PublishedUrl Property
The URL of the current page once it is published online. It may be empty if the user did not provide the [BaseUrl](WebSiteProperties-Struct#baseurl-property) when he created the Website. The page does not necessarily exist online, the address is calculated according to the parameters of the website, the user may not have published the website yet. This property is read only.    

**Availability**  
`2021.2` and above.

**Type**: string  

**Example**
```js
let docProperties = await PageFabric.Document.GetPropertiesAsync();
if (docProperties != null)
{
    // this is the expected page Url when the user will publish the website
    let pageUrl = docProperties.PublishedUrl;
}
```



## Title Property
The Title META provided for the current document. This property is read only.    

**Type**: string  

**Example**
```js
let docProperties = await PageFabric.Document.GetPropertiesAsync();
if (docProperties != null)
{
    let pageTitle = docProperties.Title;
}
```