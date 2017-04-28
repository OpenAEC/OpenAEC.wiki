Addin Manager is here to make sure that you are not seeing apps that you don't want to use. It simply manages what tools are being added to the Ribbon and what are being skipped. You can use the AddinManager to create a Settings File, or you can manually pre-create it for your company deployment. 

To enable an External Command to be recognized by Addin Manager, just make sure it has these Class Attributes: 

## Class Attributes
```
[Name(nameof(Properties.Resources.DeleteBackups_Name), typeof(Properties.Resources))]
[Description(nameof(Properties.Resources.DeleteBackups_Description), typeof(Properties.Resources))]
[Image(nameof(Properties.Resources.deleteBackups32), typeof(Properties.Resources))]
[PanelName(nameof(Properties.Resources.Ribbon_TabNameManagement), typeof(Properties.Resources))]
[ButtonText(nameof(Properties.Resources.DeleteBackups_ButtonText), typeof(Properties.Resources))]
public class DeleteBackups : IExternalCommand
    {
        public Result Execute(
          ExternalCommandData commandData,
          ref string message,
          ElementSet elements)
        {
        }
    }
```

If any of these Attributes is missing it will cause the AddinManager to skip your External Command from being shown in the Addin Manager UI, hence it will not be displayed on the Ribbon. In some cases that's a desirable thing to do. For example the AddinManager itself is always being added to the Ribbon, so it's `ExternalCommand` class doesn't have the Attributes.

## Settings File

Addin Manager writes/reads the `OpenAEC_AddinManager.txt` settings file. That same file is used by the `ExternalApplication` and its `OnStartup` method to determine which plug-ins are being added to the Ribbon. Here's what the Settings file looks like: 

```
[
  {
    "Name": "Delete Backups",
    "Description": "Delete all family & project backup files from current document location.",
    "Panel": "Management",
    "ButtonText": " Delete\r\nBackups",
    "FullName": "OpenAEC.Revit.Management.DeleteBackups.DeleteBackups",
    "ImageName": "deleteBackups32",
    "Install": true
  }
]
```
As you can see, it's pretty straight forward to pre-create the Settings file, if you want to deploy OpenAEC to your company. 

* Name - Name of the plug-in. Has to be unique. This value is used to add your plug-in to Revit's scope so it will cause an exception if its duplicate. 
* Description - Description that will appear above the button, when mouse hovers over it. 
* Panel - Name of the Panel that you want to add your plug-in to. 
* ButtonText - Text that is being displayed under the icon on the Ribbon. 
* FullName - Full Namespace and class name of your plug-in. 
* ImageName - Name of the Large image Resource (32px image).
* Install - True if you want your plug-in to be added to the Ribbon. False if you want it to be omitted.




