_**Temporary doc**_

## Types of plugins

* **Site validation rule**  
Is used before site generation. Useful to scan each HTML file during generation and check some fixed rules (do all images have an ALT attribute ? do all hyperlinks have a tooltip ?...).

* **Button activable plugin**  
Is used to perform a specific action when the user clicks a button in the Ribbon.

## Architecture
Plugins are written in Javascript. They are executed in a specific thread, outside of the designer area.  
Plugins can not access the designer DOM.  
End users can download them using the internal Store in the application. Developers can use a "Dev Mode" to activate and debug plugins on their machine.