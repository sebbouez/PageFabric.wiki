**Usage**: PageFabric.Document  
This class provides methods to read/edit the current document.

* [Properties](#properties)
* [Events](#events)
* [Methods](#methods)



# Events

Name | Description
------------ | -------------
[HookActivated](#hookactivated-event) | Will occur when the user activates your extension via a hook (see [Hooks](Hooks-for-task-pane-extensions))
[SelectionChanged](#selectionchanged-event) | Will occur when the user selects or deselects a Part on the current active document
[TextSelectionChanged](#textselectionchanged-event) | Will occur when the user selects or deselects text on the current active document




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





## SelectionChanged Event
Will occur when the user selects or deselects an element on the current document.

**Arguments**  
* [`PartElement`](PartElement-Struct) The selected element on the document. If the user deselects all elements, the data is null.

**Example**  

``` js
PageFabric.Document.SelectionChanged(function(data) {
    if (data == null) { 
        // nothing is selected on the document
    }
    else {
        // check details from the "data" object
    }
});
```





## TextSelectionChanged Event
Will occur when the user selects or deselects text on the current document.

**Availability**  
`2021.2` and above.

**Arguments**  
* `string` The selected text on the document. If the user deselects text, the data is empty.

**Example**  

``` js
PageFabric.Document.TextSelectionChanged(function(text) {
    document.getElementById("myDiv").innerHTML = "You selected: '" + text + "'";
});
```









# Methods

Name | Description
------------ | -------------
[AppendPartAsync(string)](#appendpartasyncstring-method) | Adds an element to the current page
[GetPartByIdAsync(string)](#getpartbyidasyncstring-method) | Returns a Part with the provided ID
[GetPropertiesAsync()](#getpropertiesasync-method) | Returns the current page Properties
[GetSelectedTextAsync()](#getselectedtextasync-method) | Returns the selected text from the current page
[GetSelectionAsync()](#getselectionasync-method) | Returns the selected Part from the current page
[RemovePartAsync(string)](#removepartasyncstring-method) | Removes a specified Part (using its InternalID) from the current page
[ReplaceSelectedTextAsync(string)](#replaceselectedtextasyncstring-method) | Replaces the current selected text on the page
[SelectPartAsync(string)](#selectpartasyncstring-method) | Visually select a part on the page using its InternalID


## AppendPartAsync(string) Method
Appends an element on the page, just under the current selected element. If no element is selected, it will be added at the bottom of the page content area.

**Arguments**
* `string` The piece of HTML code to append on the page.

**Returns**
* `string` The internal Id of the created Part on the page.

**Exceptions**  
An error will be thrown if the provided html contains unsupported element, such as: `iframe`, `script`, `link`, `style`, `object`.

**Example** 
``` js
PageFabric.Document.AppendPartAsync("<h1>Lorem ipsum</h1>").then(function (r) {
    // everything is OK
}, function(er) {
    // display a message
});
```



## GetPartByIdAsync(string) Method
Returns a Part with a provided InternalID. If no Part was found with the provided ID, it will return null.

**Availability**  
`2021.1` and above.  

**Arguments**
* `string` The InternalID of a Part.

**Returns**
* [`PartElement`](PartElement-Struct) The found Part. If the is no Part with the provided InternalId, the result is null.

**Exceptions**
* `NoPageOpenedError` Will occur when no page is currently opened.
* `EmptyValueError` Will occur when no argument is provided.

**Example** 
``` js
let partId = "6fcec89f-be8a-4c7d-8115-fd1ff98a8e95";
PageFabric.Document.GetPartByIdAsync(partId).then(function (part) {
    // Do something with the "part" argument
}, function (e) {
    // treat the error if there is one
});
```




## GetPropertiesAsync() Method
Returns the selected text from the current page.

**Arguments**
* None

**Returns**
* [`DocumentProperties`](DocumentProperties-Struct) The current page properties. If there is no page opened, the result is null.

**Example** 
``` js
let docProperties = await PageFabric.Document.GetPropertiesAsync();
if (docProperties != null)
{
    let pageDescription = docProperties.Description;
}
```




## GetSelectedTextAsync() Method
Returns the selected text from the current page.

**Arguments**
* None

**Returns**
* `string` The selected text from the current page. If the user did not select text, the result is empty.

**Example** 
``` js
let selectedText = await PageFabric.Document.GetSelectedTextAsync();
document.getElementById("myDiv").innerText = "You selected " + selectedText;
```



## GetSelectionAsync() Method
Returns the selected HTML Part from the current page.

**Arguments**
* None

**Returns**
* [`PartElement`](PartElement-Struct) The selected Part from the current page. If the user did not select anything, the result is null.

**Example** 
``` js
let selectedObject = await PageFabric.Document.GetSelectionAsync();
if (selectedObject != null) {
    // do something with the selected Part
}
else {
    // do something when there is no selection
}
```



## RemovePartAsync(string) Method
Removes a Part from the current page, using its InternalID.    
If there is no Part with this InternalID, nothing will happen.

**Arguments**
* `string` The InternalID of the Part you want to remove.

**Returns**
* None

**Exceptions**
* `NoPageOpenedError` Will occur when no page is currently opened.
* `EmptyValueError` Will occur when no argument is provided.

**Example** 
``` js
let partId = "6fcec89f-be8a-4c7d-8115-fd1ff98a8e95";
PageFabric.Document.RemovePartAsync(partId).then(function () {
    // This method returns nothing when it works
}, function (e) {
    // treat the error if there is one
});
```





## ReplaceSelectedTextAsync(string) Method
Replaces the selected text on the current page with the specified value. The value must be pure text. No HTML will be interpreted.  
If there is no selection at that time, nothing will happen.

**Arguments**
* `string` The text to set in place of the current selection.

**Returns**
* None

**Exceptions**
* `NoPageOpenedError` Will occur when no page is currently opened.

**Example** 
``` js
PageFabric.Document.ReplaceSelectedTextAsync("hello world").then(function (r) {
    // success
}, function(er) {
    if (er == "NoPageOpenedError")
    {
        // no page is opened
    }
});
```




## SelectPartAsync(string) Method
Visally selects a part on the page (adds the selection adorner around the element) using its InternalID. If there is no element with this ID, nothing happens.

**Availability**  
`2021.1` and above.

**Arguments**
* `string` The InternalID of the element you want to visually select.

**Returns**
* None

**Exceptions**  
* `NoPageOpenedError` Will occur when no page is currently opened.
* `EmptyValueError` Will occur if you don't pass any argument to the method.

**Example** 
``` js
// select a part on the page using an InternalID
await PageFabric.Document.SelectPartAsync("0af0beb3-cda1-4af3-a552-c74aa2e2e0f3");
```