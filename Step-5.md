### [[Previous Step|Step 4]]

# [cfg.ts](https://raw.githubusercontent.com/gunjandatta/sp-ribbonSecurityGroup/master/src/cfg.ts)

The [gd-sprest](https://gunjandatta.github.io/topics/automation) library has Helper components to make SharePoint development easier.

## Import the Libraries

```
import { Helper, Web } from "gd-sprest";
import Strings from "./strings";
```

## Create the Configuration

Utilize the intellisense to help build the configuration. The configuration has the ability to create custom actions against the site collection and/or web. We will create a custom action that will be deployed against the web for this demo. The configuration file will also contain methods for adding/removing the required security group for this solution.

```
/**
 * Configuration
 */
export const Configuration = {
    // Custom Action - References the script in the web
    CustomAction: Helper.SPConfig({
        CustomActionCfg: {
            Web: [{
                Name: "RibbonSecurityGroup",
                Title: "Ribbon Security Group",
                Description: "Displays a ribbon button, if the user belongs to the group",
                Location: "ScriptLink",
                ScriptSrc: "~site/siteassets/ribbonSecurityGroup.js",
                Scope: 100000
            }]
        }
    }),

    // Adds the security group
    AddSecurityGroup: () => {
        // See if the security group exists
        Web().SiteGroups().getByName(Strings.SecurityGroupName).execute(
            // Group exists
            group => {
                // Log
                console.log("The security group '" + Strings.SecurityGroupName + "' already exists.");
            },

            // Create it if it exists
            () => {
                // Create the security group
                Web().SiteGroups().add({
                    Title: Strings.SecurityGroupName
                }).execute(group => {
                    // Log
                    console.log("The security group '" + Strings.SecurityGroupName + "' was created successfully.");
                });
            }
        );
    },

    // Removes the security group
    RemoveSecurityGroup: () => {
        // Get the security group
        Web().SiteGroups().getByName(Strings.SecurityGroupName).execute(
            // Group Exists
            group => {
                // Remove it
                Web().SiteGroups().removeById(group.Id).execute(() => {
                    // Log
                    console.log("The security group '" + Strings.SecurityGroupName + "' was removed successfully.");
                });
            },

            // Group doesn't exist
            () => {
                // Log
                console.log("The security group '" + Strings.SecurityGroupName + "' doesn't exist.");
            }
        );
    }
}
```

### [[Next Step|Step 6]]