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