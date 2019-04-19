### [[Previous Step|Step 3]]

# [ribbonBtn.ts](https://raw.githubusercontent.com/gunjandatta/sp-ribbonSecurityGroup/master/src/ribbonBtn.ts)

The [gd-sprest](https://gunjandatta.github.io) library has Helper components to make SharePoint development easier.

## Constants ("./src/strings.ts")

This solution will need to reference a static value. The security group name will be defined as a constant for this solutions.

```
export default {
    SecurityGroupName: "Demo Security Group"
}
```

## Import the libraries

```
import { ContextInfo, Web } from "gd-sprest";
import { Components } from "gd-sprest-bs";
import Strings from "./strings";
```

## Create the Component

The 'Ribbon Button' component will create the ribbon link. A security group will be defined for this solution When clicked, the user's information will be pulled from the REST API and displayed in a modal dialog.

```
```

### [[Next Step|Step 5]]