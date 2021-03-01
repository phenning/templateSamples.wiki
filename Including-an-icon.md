In order to add an icon to be displayed in the new project dialog you need to add the icon and some metadata to a host-specific configuration file to your template:


Create a host file named "ide.host.json" along side your template.json file and include it with your template.

`{
   "icon": "ide/AppIcon.png"
}`

Also package the icon itself. 
The icon should be located at the path specified in the ide.host.json file. It is recommended that you place the icon within a subfolder as shown.

