PageFabric tasks pane extensions are new ways to extend the application by adding custom panes that add features for end users. Task panes are web pages included in PageFabric in a separate chromium process. Task panes must use the PageFabric JS API to interact with documents and UI.

> **Note**: Task panes websites must be hosted online and accessible with https protocol. Online hosting may incur service charges.
 
## Architecture
![](https://github.com/sebbouez/PageFabric/blob/master/WikiAssets/pf_api1.png)

## Security
Some features are disabled in task pane extensions, such as: Javascript "alert", "prompt", "confirm", "window.open". Also, you cannot open a new browser window using "target='_blank'". Consider making your extension a good UI using layers or custom alerts and input dialogs.

## What's next?
* [Create a task pane extension using the Javascript API](Creating-a-task-pane-extension-using-Javascript-API)
* [Read the Javascript API Reference](Javascript-API-Reference-Overview)