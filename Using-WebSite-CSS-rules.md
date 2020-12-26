Here are the CSS classes you can use when you create HTML elements on the user document (see the Ideas! extension [here](https://github.com/sebbouez/PageFabric/tree/master/Examples/Extensions/Ideas)).  
Have a look at the [AppendPartAsync method](Document-class#appendpartasyncstring-method) to learn more about how to add custom parts to the user page.

# Text formatting
Use these CSS classes to add color to your HTML text elements.  
Have a look at [SitePalette Struct](SitePalette-Struct) to understand how color palette works.
``` css
/* These colors are theme dependent */
.text-black
.text-white
.text-neutralDark
.text-neutralPrimary
.text-primaryAlt
.text-secondary
.text-tertiary
.text-primary

/* These colors are not theme dependent */
.text-shared-red20
.text-shared-redorange10
.text-shared-bluemagenta30
.text-shared-purpledark
.text-shared-bluedark
.text-shared-tealdark
.text-shared-bluemid
.text-shared-orangelight
.text-shared-greendark
```

## Examples

![](https://github.com/sebbouez/PageFabric/blob/master/WikiAssets/cssstyle_text.png?raw=true)

```js
// this will add a heading 1 with theme color and a paragraph
let customHTML = "<h1 class='text-primary'>Lorem ipsum dolor sit amet</h1><p class='text-black'>Lorem ipsum dolor sit amet consetguir.</p>";
await PageFabric.Document.AppendPartAsync(customHTML);
```


# Background formatting
Use these CSS classes to add background to your HTML elements.  
Have a look at [SitePalette Struct](SitePalette-Struct) to understand how color palette works.

``` css
/* These colors are theme dependent */
.pf-background-black
.pf-background-neutralDark
.pf-background-neutralLight
.pf-background-neutralLighter
.pf-background-neutralLighterAlt
.pf-background-neutralPrimary
.pf-background-neutralPrimaryAlt
.pf-background-neutralQuaternary
.pf-background-neutralQuaternaryAlt
.pf-background-neutralSecondary
.pf-background-neutralTertiary
.pf-background-neutralTertiaryAlt
.pf-background-themeDark
.pf-background-themeDarkAlt
.pf-background-themeDarker
.pf-background-themeLight
.pf-background-themeLighter
.pf-background-themeLighterAlt
.pf-background-themePrimary
.pf-background-themeSecondary
.pf-background-themeTertiary
.pf-background-white

/* These colors are not theme dependent */
.pf-background-shared-red20
.pf-background-shared-redorange10
.pf-background-shared-bluemagenta30
.pf-background-shared-purpledark
.pf-background-shared-bluedark
.pf-background-shared-tealdark
.pf-background-shared-bluemid
.pf-background-shared-orangelight
.pf-background-shared-greendark
```

## Examples

![](https://github.com/sebbouez/PageFabric/blob/master/WikiAssets/cssstyle_background.png?raw=true)

```js
// this will add 3 divs with theme colors
let customHTML = "<div style='display:inline-block; width:50px; height:50px; margin:10px;' class='pf-background-primary'></div>";
customHTML += "<div style='display:inline-block; width:50px; height:50px; margin:10px;' class='pf-background-neutralTertiary'></div>";
customHTML += "<div style='display:inline-block; width:50px; height:50px; margin:10px;' class='pf-background-themeLighterAlt'></div>";
await PageFabric.Document.AppendPartAsync(customHTML);
```