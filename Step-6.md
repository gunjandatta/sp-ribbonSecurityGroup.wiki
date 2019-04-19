### [[Previous Step|Step 5]]

# [index.ts](https://raw.githubusercontent.com/gunjandatta/sp-ribbonSecurityGroup/master/src/index.ts)

The main source file will create the global variable for this project.

## Import the Project Components

```
import { Configuration } from "./cfg";
import { RibbonButton } from "./ribbonBtn";
```

## Global Variable

We will create a global variable for the configuration.

```
// Create a global variable to reference the configuration
window["RibbonSecurityGroup"] = { Configuration };
```

## Create Ribbon Button

Since the custom action loads this library, we'll want to create an instance of the ribbon link when it's loaded. We'll want to wait for the page to be loaded, to ensure the top ribbon element is available.

```
// Wait for the document to be loaded
window.addEventListener("load", () => {
    // Create an instance of the ribbon
    RibbonButton();
});
```

### [[Next Step|Step 7]]