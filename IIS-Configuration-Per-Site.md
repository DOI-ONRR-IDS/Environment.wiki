This document details the configuration steps necessary whenever a new site or app pool is created on an existing IIS server.

# New Site
1. Open the `Internet Information Services (IIS) Manager`
1. Expand the server under the `Connections` pane on the left of the window
1. Expand the `Sites` under the `Connections` pane on the left of the window
1. Click on the site in question.
1. Click on `Advanced Settings...` under the `Manager Website` pane on the right of the window
1. For `(General) > Preload Enabled`, select "True"
1. Click `OK`

# New App Pool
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