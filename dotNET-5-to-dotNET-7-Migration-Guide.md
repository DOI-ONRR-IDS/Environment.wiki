# Process for all developers
This only needs to be done once per machine.
1. Download and install the [.NET 7 SDK for Windows](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)
1. Restart Visual Studio

# Process for IIS Servers
This only needs to be done once per machine.
1. Download and install the [.NET 7 Runtime Hosting Bundle for Windows](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)
1. Restart IIS

# Process for migrating individual applications
1. Download and install the [.NET 7 SDK for Windows](https://dotnet.microsoft.com/en-us/download/dotnet/7.0), if not already present on the machine
    1. Restart Visual Studio
1. Open the solution in Visual Studio
1. Ensure you're on the "dev" branch
1. Create a new branch named "feature-upgrade_to_dotnet_7"
    - `git switch -c feature-upgrade_to_dotnet_7`
1. For each project in the solution:
    1. Right click the project in the Solution Explorer pane of Visual Studio
    1. Click "Properties"
    1. At the top, under the "Application" > "General" section, set "Target Framework" to ".NET 7.0"
        - If the project is targeting ".NET Standard", no change is needed. Skip the rest of these steps
    1. Save and close the Properties
    1. Right click the project in the Solution Explorer pane of Visual Studio
    1. Click "Manage NuGet Packages..."
    1. Click the "Updates" tab
    1. Set the "Package source" dropdown to "all"
    1. Click the refresh button (beside the search bar), if results don't appear automatically
    1. Select all dependencies and click "Update"
        - NB: There may be newer versions of the dependencies released after this guide. For instance, you may see "8.*.*" versions of Microsoft packages, which target .NET 8 rather than .NET 7. For any such packages, you'll need to individually click into each entry, select the latest "7.*.*" version in the "Version" dropdown, and click "Update" beside the "Version" dropdown.
    1. For each "...\Properties\PublishProfiles\\*.pubxml" files, set the "TargetFramework" line to "net7.0"
    1. For each "...\appsettings.*.json" file, add `TrustServerCertificate=True;` to the end of each line within the "ConnectionStrings" category
    1. Switch to the folder view in the Solution Explorer. This is the left-most, purple icon at the top of that pane.
        1. Double click the "Folder View" entry
        1. For each "...\\.github\workflows\\\*.yml" file:
            1. Double click to open the file
            1. Change any "dotnet-version" lines to "7.x"
        1. Switch back to the normal view by double clicking the .sln file
    1. Click the "Build" > "Rebuild Solution" entry in the toolbar of Visual Studio
        - This may find a number of errors in the "Error List" pane at the bottom of Visual Studio. The one known breaking change is that models that implemented `IHasSoftDelete` must now explicitly implement the `IsActive` property. This is the recommended code to add to such models: 
        ```public bool IsActive => DeletedAt == null || DeletedAt == DateTime.MinValue;```
1. Run the application to test for any regressions
1. PR the new branch in `dev`
