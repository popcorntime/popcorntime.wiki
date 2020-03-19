If you are interested in doing a windows build while waiting for a new release, here is one approach.

It assumes some familiarity with PowerShell command line and git command or git desktop. 
It also assumes you didn't have nodejs or yarn already installed.

This was tested on Win10 build 19582 Win64.

## 1. Install chocolatey from https://chocolatey.org/install
* download the PowerShell script and save locally https://chocolatey.org/install.ps1
* open admin PowerShell and set execution policy to allow unsigned scripts (only needed if you never did this before and only do this if you fully understand the security implications.)
* run script you saved above
* close and re-open the admin PowerShell session

## 2. Clone the popcorn-desktop repo
* i will assume you know how to do this.

## 3. Install yarn
* choco install nodejs
* choco install yarn
* yarn add gulp

## 4. build popcorn-time
* ensure you are at root of popcorn-time cloned repo
* yarn gulp build

There are some dependency errors shown these do not seem to cause an issue. Please feel free to add contributions to this wiki.