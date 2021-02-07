When you build custom parts for PageFabric, you may want to use some images.  
You can access the website assets collection by using the `assets://` protocol.  
The `assets://` protocol will give access to the /assets/ folder of the current website.  

The /assets/ folder contains:
* /images/ subfolder -> the images and videos used by the current website (hmm, yes, bad name for this folder!)
* /css/ subfolder -> the css stylesheets used by the current website
* /scripts/ subfolder -> the javascript files used by the current website
* /documents/ subfolder -> the shared documents used by the current website, for example downloadable documents (*.pdf, *.xlsx...)


## Examples

### Use an existing image
This example will use an existing file in the current website assets collection.

```js

let myDiv = "<div style='background:url(assets://images/background.png); width:200px; height:200px'></div>";

PageFabric.Document.AppendPartAsync(myDiv).then(function (r) {
    // everything is OK
}, function(er) {
    // display a message
});

```

### Import an image and use it
This example will download an image from your extension website (using [TryImportAssetsAsync Method](WebSite-Class#tryimportassetsasyncarray-method)) to the user's website assets collection and use it as a background after the operation is successful. 

```js

// prepare a list of images to download
let images = new Array();
images.push("https://myextensionwebsite.com/download/background.png");

// call the method and give the array as parameter
PageFabric.WebSite.TryImportAssetsAsync(images).then(function(r) {
    if (r == true) {
        // The image has been imported correctly, we can now use it as a background
        // the file name is preserved after the import operation
        // so the image in the website collection is "background.png"
        CreateDiv("background.png");
    } else {
        // the user has refused to download the images.
    }
}, function(er) {
    // manage the error
});

function CreateDiv(image) {

    let myDiv = "<div style='background:url(assets://images/" + image + "); width:200px; height:200px'></div>";

    PageFabric.Document.AppendPartAsync(myDiv).then(function (r) {
        // everything is OK
    }, function(er) {
        // display a message
    });

}

```