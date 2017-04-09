## 1. Install Mongo
Before of all you have to install mongo. I recommend this way...

* [Download and Install Mongo](https://www.mongodb.com/download-center#community), choose the version with SSL

* Go to disk C and create this folders `C:\data\db`

  ![](https://github.com/ThreadsCompany123/images/blob/master/img3.PNG?raw=true)

  ![](https://github.com/ThreadsCompany123/images/blob/master/img4.PNG?raw=true)

* Restart the computer

## 2. Install Chocolatey
Chocolatey is a package manager similar to [Homebrew](https://brew.sh/index_es.html) for Mac.

* You just have to open the **cmd** as administrator and paste this code

  `@powershell -NoProfile -ExecutionPolicy unrestricted -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin`

* Make sure the installation was correct, open normally the **cmd** and write `choco --version`

## 3. Install Git
As we have Chocolatey, you just have to write in the **cmd**:

`choco install git`

## 4. Install [Nodist](https://github.com/marcelklehr/nodist) (Node Version Manager for Windows)

`choco install nodist`

*Adapt require 4.2.2 Node version.*

`nodist global 4.2.2`

[Nodist](https://github.com/marcelklehr/nodist)


## 5. Install grunt-cli and adapt-cli

`npm install -g grunt-cli`

`npm install -g adapt-cli`

# That's all the pre-requisites!
Now, you can continue to [Step 2](https://github.com/adaptlearning/adapt_authoring/wiki/Developer's-Install)