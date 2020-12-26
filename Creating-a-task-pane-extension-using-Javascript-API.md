First, make sure you have read the [Task pane extensions concept](PageFabric-Task-pane-extensions). 

Here are the prerequisites to start in good conditions:
* You know Javascript and how the Web works
* You are used to create and debug Web applications using Chromium dev tools
* You own a dedicated space on the Web to host your creations
* You have activated HTTPS on your website

## Create your first page
Open your favorite code editor to create a new web project. It will contain the HTML, JS and CSS files to run your extension correctly.  
In this example, we will use [Visual Studio Code](https://code.visualstudio.com/).

1. Create a new HTML file
1. Create a default HTML structure
1. Add a script tag `<script src="local://pfapi.js"></script>` in the `head` section of your page

Your file should look like that at this point:
```html
<!DOCTYPE html>
<html lang="en-US">
<meta charset="utf-8">
<head>
    <script src="local://pfapi.js"></script>
</head>
<body>

</body>
</html>
```

The `local://pfapi.js` tag will include all required methods when your page will be loaded in PageFabric.  
In the `body` section, add a `script` tag to add some Javascript code.

```html
<script>
(async () => {
    let appVersion = await PageFabric.Client.GetApplicationVersionAsync();
    document.write("Hello from PageFabric V" + appVersion);
})();
</script>
```
> **Please note**: The Javascript API works asynchronously. If you need to learn about sync/async programming in Javascript, have a look at [https://javascript.info/async-await](https://javascript.info/async-await)

Save your file.  
Now it should look like this:

```html
<!DOCTYPE html>
<html lang="en-US">
<meta charset="utf-8">
<head>
    <script src="local://pfapi.js"></script>
</head>
<body>

<script>
(async () => {
    let appVersion = await PageFabric.Client.GetApplicationVersionAsync();
    document.write("Hello from PageFabric V" + appVersion);
})();
</script>

</body>
</html>
```
You can download the sample file here: [https://github.com/sebbouez/PageFabric/blob/master/Examples/Extensions/taskpane_1.html](https://github.com/sebbouez/PageFabric/blob/master/Examples/Extensions/taskpane_1.html)

## What's next?
* [Debug your task pane extension](Use-Dev-Mode-to-debug-your-extensions)
* [Learn how to use WebSite theme CSS rules](Using-WebSite-CSS-rules)
* Deploy your extension on your Web Host (soon!)
* Register your extension in PageFabric Marketplace (soon!)