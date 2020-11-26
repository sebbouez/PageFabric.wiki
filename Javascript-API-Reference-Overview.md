The Javascript API exposes objects and methods to interact with the application and the documents.

## Using the API library in your task pane extensions
You need to import the API library to be able to use the objects and interact with the application.  
In the `head` section of your HTML files, add the reference to `local://pfapi.js` script.

```html
<head>
    <script src="local://pfapi.js"></script>
</head>
```

The `local://` protocol is used in PageFabric runtime to import the required resources.

## Concepts and prerequisites

To guarantee the best user experience, all available methods in the API are asynchronous. If you are not familiar with sync/async programming model, you can read those great tutorials:
* [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)
* [https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Async_await](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Async_await)
* [https://javascript.info/async-await](https://javascript.info/async-await)

## Available objects and methods
As the application evolves over time, we add objects and methods to the API to make sure you can really create richer experiences.  
PageFabric is distributed in the Microsoft Store for Windows 10, which by default, installs updates when they are published. Nevertheless, some users can decide to disable this feature and update their apps on demand.
So, you may sometimes face an older version of PageFabric that doesn't support your latest code.  
A good habit could be to check the application version in your code to be sure that everything will work correctly in older versions.  
See [PageFabric.Client.GetApplicationVersionAsync()](Client-class#getapplicationversionasync-method)


## Security & limitations
Some features are disabled in task pane extensions, such as:
* Javascript `alert` command
* Javascript `prompt` command
* Javascript `confirm` command
* Javascript `window.open` command
* HTML `target="_blank"` attribute

Consider making your extension a good UI using layers or custom alerts and input dialogs.

