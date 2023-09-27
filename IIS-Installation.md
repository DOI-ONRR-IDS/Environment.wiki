# Introduction
This document details the standard method of installing and configuring IIS on a server. All steps below will assume you are remotely-connected (RDP) to the server on which IIS is to be installed.

## Prerequisites
* A Windows Server machine with RDP enabled
* Remote user rights for yourself into said machine
* Local administrator rights for yourself on said machine (your elevated account)

# Install IIS
* Press CTRL+R to open the "Run" window
* Type "appwiz.cpl" and press ENTER
* Click "Turn Windows features on or off"
* Click "Next", if it opens to the "Before You Begin" tab
* Installation tab:
    * Select "Role-based or feature-based installation"
    * Click "Next"
* Server Selection tab:
    * Select "Select a server from the server pool"
    * Make sure the current machine is highlighted in the "Server Pool" table
    * Click "Next"
* Server Roles tab:
    * Check "Web Server (IIS)"
    * Click "Next"
* Features tab:
    * Check ".NET Framework 4.7 Features"
        * Check "ASP.NET 4.7"
        * Under "WCF Services":
            * Check "TCP Port Sharing"
    * Click "Next"
* Web Server Roles (IIS) tab:
    * Click "Next"
    * Role Services tab:
        * Check the following boxes:
            * Web Server
                * Common HTTP Features
                    * Default Documentation
                    * HTTP Errors
                    * Static Content
                    * HTTP Redirection
                * Health and Diagnostics
                    * HTTP Logging
                    * Request Monitor
                    * Tracing
                * Performance
                    * Static Content Compression
                    * Dynamic Content Compression
                * Security
                    * Request Filtering
                    * Windows Authentication
                * Application Development
                    * .NET Extensibility 4.7
                    * ASP.NET 4.7
                    * ISAPI Extensions
                    * ISAPI Filters
                    * WebSocket Protocol
            * Management Tools
                *  IIS Management Console
                *  IIS Management Scripts and Tools
                *  Management Services
        * Click "Next"
* Confirmation tab:
    * Check "Restart the destination server automatically if required"
        * Click "Yes", if there's a confirmation popup
    * Click "Install"

# Install IIS Modules
IIS Modules used to be installed via the "Web Platform Installer" and many guides written before 2023 will reference it. That repository has since been discontinued. All the IIS modules are now hosted at https://www.iis.net/downloads

## Web Deploy
* Navigate to https://www.iis.net/downloads/microsoft/web-deploy
* Click the "English" "x64 Installer" link at the bottom of the page
* Open the installer
    * Click "Next"
    * Accept License
    * Click "Complete" installation type
    * Click "Install"

### Allow Windows Auth for Web Deploy
1. Open the `Registry Editor`
1. Navigate to `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\WebManagement\Server`
1. Add a new `DWORD` named "WindowsAuthenticationEnabled"
1. Edit the new `DWORD` and set its value to "1"
1. Close the `Registry Editor`
1. Open the `Services` window
1. Restart the "Web Management Service" entry
1. Close the `Services` window

### Configure Web Deploy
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


## URL Rewrite
* Navigate to https://www.iis.net/downloads/microsoft/url-rewrite
* Click the "English" "x64 Installer" link at the bottom of the page
* Open the installer
    * Accept License
    * Click "Install"

## IIS Compression
* Navigate to https://www.iis.net/downloads/microsoft/iis-compression
* Click the "English" "x64 Installer" link at the bottom of the page
* Open the installer
    * Accept License
    * Click "Install"

# .NET Runtimes
The server needs each version of the .NET runtime which our sites use. Most of the ".NET Framework" sites are on ".NET Framework 4.7", which was installed during the IIS configuration above. However, the ".NET Modern" sites will need extra runtimes installed.

Here are the current runtimes needed but this list may be out-of-date as sites are updated:
* [.NET 7.0](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-aspnetcore-7.0.11-windows-hosting-bundle-installer)

# Configure IIS
* Open IIS Configuration Manager
* Click on the local server in the list on the left
* Click on Authentication box
* Click the "Windows Authentication" entry
* Click "Enable" on the right