### [[Previous Step|Step 7]]

# Demo

Now that we have built the solution, we'll demo it in SharePoint Online. These solutions are designed to work in SP 2013 and SharePoint Online Classic Pages only. For modern pages, you will need to use a SPFx project. Make sure you view the site in "Classic Mode".

## Copy Assets

The custom action's configuration has the ```demoSecurityGroup.js``` file in the ```~site/siteassets``` folder. Copy the file to the site assets folder.

## Install the Solution

### Load the Library

Press F-12 to access the browser's console. Type the following into the console:

```
var s = document.createElement("script"); s.src = "/sites/demo/siteassets/demoSecurityGroup.js"; document.head.appendChild(s);
```

This will load our library and make the ```RibbonSecurityGroup``` global variable available.

### Installation

Create the custom action by installing the solution. Afterwards, create the security group.

```
RibbonSecurityGroup.Configuration.CustomAction.install();
RibbonSecurityGroup.Configuration.AddSecurityGroup();
```

_Note - If you are using IE, the 'Promise' library will need to be included. Reference the [webpack configuration](https://gunjandatta.github.io/dev/webpack) documentation for additional details._

[[https://github.com/gunjandatta/sp-ribbonSecurityGroup/blob/master/images/installSolution.png|alt=install solution]]

## Ribbon Button

After refreshing the page, the ribbon link won't be displayed. Navigate to the security group we created, and ensure the current user is part of the group. For this solution it's `Demo Security Group`. Once the user is part of the group, the ribbon button will be displayed on the page.

[[https://github.com/gunjandatta/sp-ribbonSecurityGroup/blob/master/images/ribbonButton.png|alt=ribbon button]]

Clicking on the button will display the users in the group.

[[https://github.com/gunjandatta/sp-ribbonSecurityGroup/blob/master/images/usersInGroup.png|alt=users in group]]

## Uninstall the solution

To uninstall the solution, simply run the following:

```
RibbonSecurityGroup.CustomAction.uninstall();
RibbonSecurityGroup.RemoveSecurityGroup();
```

[[https://github.com/gunjandatta/sp-ribbonSecurityGroup/blob/master/images/uninstallSolution.png|alt=uninstall solution]]