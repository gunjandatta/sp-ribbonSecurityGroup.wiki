### [[Previous Step|Step 5]]

# [index.ts](https://raw.githubusercontent.com/gunjandatta/sp-ribbonSecurityGroup/master/src/index.ts)

The main source file will create the global variable for this project.

## Import the Project Components

```
import { Helper } from "gd-sprest-bs";
import { Configuration } from "./cfg";
import { RibbonButton } from "./ribbonBtn";
```

## Global Variable

We will create a global variable for the configuration. Since we are using a custom action, we'll want to add some code to wait for the "sp.js" core lib to be loaded.

```
// Create a global variable to reference the configuration
window["RibbonSecurityGroup"] = { Configuration };

// Wait for the SP library to be available, before creating an instance of the ribbon button
Helper.SP.SOD.executeOrDelayUntilScriptLoaded(RibbonButton, "sp.js");
```

### [[Next Step|Step 7]]