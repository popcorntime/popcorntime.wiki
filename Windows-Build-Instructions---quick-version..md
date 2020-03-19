If you are interested in windows builds here is one approach.
It assumes some familiarity with PowerShell command line and git command or git desktop

## 1. Install chocolatey from https://chocolatey.org/install
* download the PowerShell script and save locally
* open admin PowerShell and set execution policy to allow unsigned scripts (only needed if you never did this before)
* run script you saved above
* close and re-open the admin PowerShell session

## 2. Clone the popcorn-desktop repo
* i will assume you now how to do this.

## 3. Install yarn
* choco install nodejs
* choco install yarn
* yarn add gulp

4. build popcorn-time
* ensure you are at root of popcorn-time cloned repo
* yarn gulp build

There are some dependency errors shown these do not seem to cause an issue.