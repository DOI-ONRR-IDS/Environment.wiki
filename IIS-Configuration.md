Sites are hosted on IIS. Below are the steps to prepare the IIS server for hosting the sites.

# Web Deploy
Web Deploy is an extension for IIS that allows for managed deployment of websites.

## Install "Web Deploy 3.6 without bundled SQL support"
1. Open the `Microsoft Web Platform Installer`
1. Click on the search bar in the top right of the window
1. Type "Web Deploy 3.6 without bundled SQL support" and press `Enter`
1. Click the `Add` button next to the line for "Web Deploy 3.6 without bundled SQL support"
    * Ensure that the bottom left of the window reads "1 Item to be installed" after you click `Add`
1. Click `Install` in the bottom right of the window
1. Follow the installation wizard to finish the Web Deploy installation
1. Close the `Microsoft Web Platform Installer`

## Allow Windows Auth for Web Deploy
1. Open the `Registry Editor`
1. Navigate to `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\WebManagement\Server`
1. Add a new `DWORD` named "WindowsAuthenticationEnabled"
1. Edit the new `DWORD` and set its value to "1"
1. Close the `Registry Editor`
1. Open the `Services` window
1. Restart the "Web Management Service" entry
1. Close the `Services` window

## Configure Web Deploy
1. Open the `Internet Information Services (IIS) Manager`
1. Click on the server entry at the top of the `Connections` pane on the left of the window
1. Double-click the `Management Service` item
1. Ensure that the following settings are correct (If you need to make changes, you may need to stop the management service, first):
    * `Enable remote connections`: Checked
    * `Identity Credentials`: Windows credentials or IIS Manager Credentials
    * `IP address`: All Unassigned
    * `Port`: 8172
    * `SSL certificate`: WMSVC-SHA2
    * `Access for unspecified clients`: Allow
1. If the service is stopped, click `Start` under `Actions` on the right of the window
1. Expand the server entry under the `Connections` pane
1. Expand the `Sites` entry under the `Connections` pane
1. For each site that needs to be deployed with Web Deploy:
    1. Click the site under the `Connections` pane (Create the site, if it doesn't exist)
    1. Double click the `IIS Manager Permissions` entry
    1. Click `Add User...` under the `Actions` pane in the right of the window
    1. Select the `Windows` type
    1. Click `Select...`
    1. Click the `Object Types...`
    1. Check the `Groups` type
    1. Click `OK`
    1. Click `Locations...`
    1. Select `Entire Directory\doi.net\mms.doi.net`
    1. Click `OK`
    1. Type "IMSG MRM ITC DEV USERS" into the textarea
    1. Click `Check Names` and ensure the that name becomes underlined
    1. Click `OK`
    1. Repeat these steps for the "IMSG MRM ITC DEV USERS NE" group

# .NET 5

1. Open the `Add or remove programs` window
1. Search for ".NET"
1. If there are entries for the .NET 5 runtime, you can skip the rest of these steps
1. Close the `Add or remove programs` window
1. Navigate to "https://dotnet.microsoft.com/en-us/download/dotnet/5.0" or search for ".net 5 sdk"
1. Install the "Hosting Bundle" under "ASP.NET Core Runtime 5.x.x"

# Application Initialization Module

1. Start a `cmd` session as Administrator
1. Enter `dism /online /enable-feature /featurename:IIS-ApplicationInit`
    * You should see a progress bar as the feature is installed. If not, you may need to press `CTRL+C`
1. Enter `cd inetsrv`
1. Enter `appcmd list config /section:globalModules | findstr warmup.dll`
1. You should see output like `<add name="ApplicationInitializationModule" ...`
1. Close the `cmd` window

# App Pool

1. Open the `Internet Information Services (IIS) Manager`
1. Expand the server entry under the `Connections` pane on the left of the window
1. Click the `Application Pools` entry
1. For each site that is using this development stack:
    1. Right-click the app pool for the site
    1. Click `Advanced Settings`
    1. Click the value cell for the row titled `Identity`
    1. Click the `...` button to the right of the cell
    1. Select `Built-in account`
    1. Select "LocalSystem"
    1. Click `OK`
    1. For `(General) > .NET CLR Version`, select "No Managed Code"
    1. For `(General) > Start Mode`, select "AlwaysRunning"
    1. For `Process Model > Idle Time-out (minutes)`, select "0"
    1. For `Recycling > Regular Time Interval (minutes)`, select "0"
    1. For `Recycling > Disable Overlapping Recycle`, select "False"
    1. Click the value cell for the row titled `Specific Times`
    1. Click the `...` button to the right of the cell
    1. Ensure that there is one entry for a low-traffic time. "01:00:00" is generally a good default
        1. If there is not already an entry, click `Add`
        1. Click the value cell under the `TimeSpan` row to the right
        1. Enter "01:00:00"
    1. Click `OK`
    1. Click `OK`
1. Click the server entry under the `Connections` pane
1. Double-click the `Authentication` entry
1. Right-click the `Anonymous Authentication` entry
1. Click `Edit...`
1. Select `Application pool identity`
1. Click `OK`

# Site

For each site that is running under this stack:

1. Open the `Internet Information Services (IIS) Manager`
1. Expand the server under the `Connections` pane on the left of the window
1. Expand the `Sites` under the `Connections` pane on the left of the window
1. Click on the site in question.
1. Click on `Advanced Settings...` under the `Manager Website` pane on the right of the window
1. For `(General) > Preload Enabled`, select "True"
1. Click `OK`