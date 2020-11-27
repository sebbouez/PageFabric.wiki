Represents the properties of a document in PageFabric (a page in a Website).

# Properties

Name | Type | Description
------------ | ------------- | -------------
[Description](#description-property) | string | The Description META provided for the current document
[Keywords](#keywords-property) | string | The Keywords META provided for the current document
[Language](#language-property) | string | The language of the current document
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


## Keywords Property
The Keywords META provided for the current document. This property is read only.    
**Type**: string  
**Example**
```js
let docProperties = await PageFabric.Document.GetPropertiesAsync();
if (docProperties != null)
{
    let pageDescription = docProperties.Keywords;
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
    let pageDescription = docProperties.Language;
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
    let pageDescription = docProperties.Title;
}
```