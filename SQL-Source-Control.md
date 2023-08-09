# Summary
Within SSMS, we use Red Gate's SQL Source Control plugin to version control our database schemas. SQL Source Control is basically a GUI on top of a normal git repository but it provides some automation in translating the SQL schema/types/roles/etc to and from files on disk that can be managed by git.

Before starting:
* You should create a folder on your local machine where you'd like to store all of your database repositories. Usual places would be under `C:/Users/{your username}/source/databases` or `C:/databases`. This folder will be referred to as your "databases folder" for the rest of this document.
* You should have a github account with access to our team organization (https://github.com/DOI-ONRR-IDS).
* You should have git, SQL Server Developer Edition, SSMS, and the Red Gate Essential Toolbelt installed. For Red Gate, you'll need to sign into their site with your gov't email to receive the license key.

# Connecting to an existing repository
If a database is already managed by a remote git repository, follow these steps to connect your local copy to it.

1. Open your terminal / powershell / git bash
1. Move the terminal to your databases folder
    - `cd c:/databases` or `cd ~/source/databases`
1. Clone the remote repository
    - `git clone https://github.com/DOI-ONRR-IDS/

# Creating a new repository
If a database is not yet managed by a remote git repository, follow these steps to connect your local copy to git and create the remote repository.