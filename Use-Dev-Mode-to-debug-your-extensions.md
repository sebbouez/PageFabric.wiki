To test your extensions and debug your code, you need to activate the Dev Mode in PageFabric.

## Activate the developer mode  
1. Go to the application settings screen (**File > Application settings**)
1. Open the **Developer mode** tab
1. Check the **Activate developer mode** feature
1. Restart the application

![](https://github.com/sebbouez/PageFabric/blob/master/WikiAssets/devmode_settings.png?raw=true)


## Load your custom extension locally
1. Open the Developer tools tab in the ribbon
2. Click **Load task pane extension** button

![](https://github.com/sebbouez/PageFabric/blob/master/WikiAssets/devmode_loadtaskpane.png?raw=true)

3. Provide your test page URL, it can be either a local file or some test server. In dev mode, you don't need to use the HTTPS protocol.

![](https://github.com/sebbouez/PageFabric/blob/master/WikiAssets/devmode_loadtaskpane2.png?raw=true)

4. Your extension should appear in a new panel on the right

![](https://github.com/sebbouez/PageFabric/blob/master/WikiAssets/devmode_customtaskpane.png?raw=true)


## Debug your code

When your task pane extension is loaded, you can **right click** to open the context menu, then select **Show dev tools**, it will open the Chromium dev tools window.

![](https://github.com/sebbouez/PageFabric/blob/master/WikiAssets/debug_taskpane.png?raw=true)