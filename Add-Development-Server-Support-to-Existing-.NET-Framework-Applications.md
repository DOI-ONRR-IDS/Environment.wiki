This document details how to add support for the external development server to existing .NET Framework ("Old Stack") applications.

1. Open the application in Visual Studio
1. Right click the solution and click "Get Latest Version (Recursive)" to ensure you have the latest code
    - Since this code is for our internal development server, any in-progress work that is not yet released to UAT or Production is fine. There's no need to try to revert to a previous check-in.

# Add new configuration
1. At the top of Visual Studio, there is a Configuration dropdown. It may say "Development", "Debug", "Testing", "Production", or similar:
![image](https://github.com/DOI-ONRR-IDS/Environment/assets/87087353/5da9bde2-d95d-470e-95d0-3e466a5f9d4f)
    - Click the dropdown and select "Configuration Manager..."
1. Click the "Active solution configuration" dropdown and select "<New...>"
1. Enter "DevelopmentPublished" into the "Name" field
1. Select either "Development" or "Testing" in the "Copy settings from" dropdown, depending on what's available
1. Ensure that "Create new project configurations" is checked
1. Click "OK"
1. Click "Close"

# Add publish profile
1. In the Solution Explorer of Visual Studio, expand the "Properties > PublishProfiles" folder
1. Copy and paste the "Testing.pubxml" file
1. Rename the pasted file to "DevelopmentPublished.pubxml"
1. Open the "DevelopmentPublished.pubxml" file
1. Change "LastUsedBuildConfiguration" to be "DevelopmentPublished"
1. Change "publishUrl" to be a path beneath "\\onrr-iis-dev\Web Apps\"
    - NB: The lowest directory names should be the same as before but note that "WebApps" changed to "Web Apps" and the server name is now "onrr-iis-dev"
1. Save and close the file

# Add web.config
1. In the Solution Explorer of Visual Studio, right click the project
1. Select "Add > New Item..."
1. Change the item's name to "Web.DevelopmentPublished.config"
    - NB: The dialog automatically appends ".cs" on the item's name. Be sure not to leave that in the field
1. Scroll down in the Solution Explorer to find the new file. It may be hidden beneath the "Web.config" file
1. Open the "Web.Testing.config" file
1. Select all contents and copy
1. Close the file
1. Open the "Web.DevelopmentPublished.config" file
1. Paste the copied contents
1. For each entry under the "ConnectionStrings" category:
    1. Change the `Server=` attribute to be "onrr-sql-dev". eg 
      ```
      <add name="dbPublicData" connectionString="Server=onrr-sql-dev;Database=PublicData;Trusted_Connection=True;" providerName="System.Data.SqlClient" xdt:Transform="SetAttributes" xdt:Locator="Match(name)"/>
      ```
1. Change the "appSettings.Environment" value to be "development":
    - ```
      <appSettings>
          <add key="Environment" value="development" xdt:Transform="SetAttributes" xdt:Locator="Match(key)"/>
      </appSettings>
      ```

# Check in the changes
1. Go to the Team Explorer tab and check in the pending changes with the note "Added Development Published profile"

# Publish the application
1. Right click the project in the Solution Explorer and select "Publish..."
1. Select the "DevelopmentPublished.pubxml" profile from the dropdown at the top of the publish window: 
![image](https://github.com/DOI-ONRR-IDS/Environment/assets/87087353/0f96fb1c-32dd-4018-aba1-64d677d1b687)
1. Click "Publish"
1. Navigate to the dev.onrr.local version of the site's address to verify that the site works
