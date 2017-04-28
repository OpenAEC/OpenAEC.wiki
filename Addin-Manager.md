Addin Manager is here to make sure that you are not seeing apps that you don't want to use. It simply manages what tools are being added to the Ribbon and what are being skipped. You can use the AddinManager to create a Settings File, or you can manually pre-create it for your company deployment. 

To enable an External Command to be recognized by Addin Manager, just make sure it has these Class Attributes: 
`[Name(nameof(Properties.Resources.DeleteBackups_Name), typeof(Properties.Resources))]
    [Description(nameof(Properties.Resources.DeleteBackups_Description), typeof(Properties.Resources))]
    [Image(nameof(Properties.Resources.deleteBackups32), typeof(Properties.Resources))]
    [PanelName(nameof(Properties.Resources.Ribbon_TabNameManagement), typeof(Properties.Resources))]
    [ButtonText(nameof(Properties.Resources.DeleteBackups_ButtonText), typeof(Properties.Resources))]`
