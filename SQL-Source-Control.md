# Summary
Within SSMS, we use Red Gate's SQL Source Control plugin to version control our database schemas. SQL Source Control is basically a GUI on top of a normal git repository but it provides some automation in translating the SQL schema/types/roles/etc to and from files on disk that can be managed by git.

Before starting:
* You should create a folder on your local machine where you'd like to store all of your database repositories. Usual places would be under `C:/Users/{your username}/source/databases` or `C:/databases`. This folder will be referred to as your "databases folder" for the rest of this document.
* You should have a github account with access to our team organization (https://github.com/DOI-ONRR-IDS).
* You should have git, SQL Server Developer Edition, SSMS, and the Red Gate Essential Toolbelt installed. For Red Gate, you'll need to sign into their site with your gov't email to receive the license key.

# Connecting to an existing repository
If a database is already managed by a remote git repository, follow these steps to connect your local copy to it.

## 1. Locating the repository
1. Open the remote repository in your browser
    - Open https://github.com/DOI-ONRR-IDS to browse the available repositories.
    - The repository you want should be named "{application_name}_Database"

## 2. Cloning the repository
1. Open your terminal / powershell / git bash
1. Move the terminal to your databases folder
    - `cd c:/databases` or `cd ~/source/databases`
1. Clone the remote repository
    - `git clone https://github.com/DOI-ONRR-IDS/{repository_name}.git`
    - This will make a new folder with the same name as the repository.
    - You may receive a message about needing to log into github, first. Choose the "Log in with browser" option, sign into github, and authorize the request.

## 3. Creating the local database
SQL Source Control cannot create the database you want to link it to. The database needs to already exist on your local SQL Server before it can be linked and managed. If you already have the local database created (with the correct Files and Filegroups. See below), skip to step 4.

How you create the local database isn't overly important. ***However, SQL Source Control does care that you have the same Files and Filegroups on your local copy as are in the git-managed configuration!*** To make this easier, here are some recommended methods:

### Create the database manually
This method is easier if you only need to create a single database. One downside is that you'll need to use SQL Data Compare to put data in the new tables after linking the database to git.

1. Open SSMS
1. Connect to both `localhost` and `onrr-sql-dev`
1. Locate the database in question in the onrr-sql-dev connection
    1. Right click the database
    1. Click "Properties"
    1. Move the properties window to the side so you don't lose it
1. Right click the "Databases" folder under the localhost server
1. Click "New Database"
1. With both the properties window and the new database window open beside each other:
    1. "Database name" = The same database name as in the properties window
    1. Click the "Filegroups" page in both windows
    1. Use the "Add Filegroup" buttons in the new database window to add any "Rows" or "FILESTREAM" Filegroups that are in the properties window
    1. Click the "Files" page in the properties window and the "General" page in the the new database window
    1. Use the "Add" button in the new database window to add all of the Files from the properties window. Make sure to match the "File Type" dropdowns
    1. Click "OK" in both windows

NB: If you make a mistake during this method, it's usually easiest to delete the database and start over. SQL is finicky about trying to rename Files and Filegroups, sometimes. Be sure to check the "Close existing connections" checkbox in the "Delete Database" window.

### Backup & restore
This method is easier if you need to create many databases at once. One benefit is that you'll get both schema and data for the database with this, meaning that you shouldn't need to do anything else after linking the database to git.

#### Create a local share
If you already have a shared folder from your local machine, feel free to skip this step.

1. Open File Explorer
1. Create a folder to temporarily store our database backups
    - A common place would be `C:/Temp` but any location will work
1. Right click the new folder
1. Click "Properties"
1. Click the "Sharing" tab
1. Click "Share..."
1. Type "everyone" into the comobox
1. Click "Add"
1. Set the "Permission Level" dropdown of the "Everyone" row to "Read/Write"
1. Click "Share"
    - You'll likely need to enter your elevated account PIN + Username

#### Backup the dev database
1. Open SSMS
1. Connect to `onrr-sql-dev`
1. Right click on the database you wish to copy
1. Hover over "Tasks"
1. Click "Back Up..."
    - "Backup type" = Full
    - "Backup component" = Database
    - "Destination" > "Back up to" = Disk
    - Click "Remove" to clear out the destinations listbox
    - Click "Add.."
    - Type "\\{your machine name}\{your shared folder}\database}.bak" into the textbox
        - eg. `\\IONCODEPC00000\Temp\eRecords.bak`
        - If you do not know your machine name, check your RDP window name or look for "About your PC" in the Windows Start Menu
    - Click "OK"
    - Click "OK"

If the backup completed successfully, you should see it in your local shared folder.

#### Restore the backup
1. Open SSMS
1. Connect to `localhost`
1. Right click the "Databases" folder under the "localhost" server
1. Click "Restore Database..."
1. "Source" = Device
1. Click "..." to browse for the backup file
    1. Click "Add"
    1. Navigate to your local shared folder and select the backup from the previous step
    1. Click "OK"
1. The "Destination" "Database" should automatically fill in with the same database name as what was backed up
1. Click "OK"

## 4. Connect to the remote repository
1. Open SSMS
1. Connect to `localhost`
1. Click the database you wish to connect to git
1. In the toolbar at the top of SSMS, click the "SQL Source Control" plugin
    - If you don't see it, you may not have Red Gate Toolbelt Essentials installed
1. Click the "Setup" tab
1. Click "Next"
1. Select "git"
1. Click "Browse..." to select the folder you made in step 2
1. Click "Link"
1. Once it completes, go to the "Get latest" tab
1. Since you just cloned the repository, the "Get latest" tab should not show any outstanding changes. If it does, you can click "Apply changes" to merge the remote schema into your local schema
    - When applying changes, you may get warnings about missing users. You can click "Acknowledge" to proceed through those warnings

# Creating a new repository
If a database is not yet managed by a remote git repository, follow these steps to connect your local copy to git and create the remote repository.

This portion of the guide assumes you already have a database and its schema created in your local SQL Server instance.

## 1. Create the remote repository
1. Open your browser to https://github.com/organizations/DOI-ONRR-IDS/repositories/new
    1. "Repository name" = {database name}_Database
        - eg. eRecords_Database, ONRR_SAT_Database
    1. "Description" = Database schema for {application name}
    1. Ensure that "Private" is selected
    1. At the bottom of the form, there may be a number of checkboxes representing external integrations (such as security scans). Uncheck all of the checkboxes that you can. Some may be forcibly checked
    1. Click "Create repository"

## 2. Create the local repository
1. Open your terminal / powershell / git bash
1. Move the terminal to your databases folder
    - `cd c:/databases` or `cd ~/source/databases`
1. Create the repository folder
    - `mkdir {repository name}`
    - eg. `mkdir eRecords_Database`
1. Move the terminal to the new folder
    - `cd {repository name}`
    - eg. `cd eRecords_Database`
1. Initialize the git repository
    - `git init`
1. Add the remote repository to your local configuration
    - `git remote add origin https://github.com/DOI-ONRR-IDS/{repository name}.git`
    - eg. `git remote add origin https://github.com/DOI-ONRR-IDS/eRecords_Database.git`
1. Ensure the "master" branch is created
    - `git branch -M master`

## 3. Connect to the remote repository
1. Open SSMS
1. Connect to `localhost`
1. Click the database you wish to connect to git
1. In the toolbar at the top of SSMS, click the "SQL Source Control" plugin
    - If you don't see it, you may not have Red Gate Toolbelt Essentials installed
1. Click the "Setup" tab
1. Click "Next"
1. Select "git"
1. Click "Browse..." to select the folder you made in step 2
1. Click "Link"
1. Once it completes, go to the "Commit" tab
1. Type "Initial commit." into the commit message box at the top of the tab
1. Click "Commit"
    - When committing changes, you may get warnings about missing users. You can click "Acknowledge" to proceed through those warnings
1. Click "OK"
1. Click "Create upstream branch and push"
    - You may get a warning about how outside changes will be pushed as well. Continue through the warning