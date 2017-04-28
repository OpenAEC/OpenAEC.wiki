Addin Manager is here to make sure that you are not seeing apps that you don't want to use. It simply manages what tools are being added to the Ribbon and what are being skipped. You can use the AddinManager to create a Settings File, or you can manually pre-create it for your company deployment. 

To enable an External Command to be recognized by Addin Manager, just make sure it has these Class Attributes: 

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
