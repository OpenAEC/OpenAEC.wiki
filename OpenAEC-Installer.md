# Build the installer from source:

In order to be able to build the OpenAEC_Installer project, you will need to add  **"Microsoft Visual Studio Installer Projects"** for your respective version of Visual Studio. To do so, navigate to: 

_Tools>Extensions and Updates_

Then search for _"Microsoft Visual Studio 2017 Installer Projects"_ or any other version you want to add. After the download process is complete, Visual Studio will ask you to re-start. 

Once you have that setup, the actual Installer will be built only when "Release" configuration is selected.

# Shortcomings:

As is right now, the default location that the installer will suggest to the user is Autodesk Revit Addins folder for 2017. User can still change the location manually, but it's not ideal. :-(