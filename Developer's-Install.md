## Introduction  
The Adapt authoring tool is a node app that provides a user interface for the Adapt framework.  

This version of instructions contains only the essential details. [A more detailed set of installation instructions is also provided.](Installing-Adapt-Origin) If you need assistance troubleshooting, consult the Adapt community's <a href="https://community.adaptlearning.org/mod/forum/view.php?id=4" target="_blank">Technical Discussion Forum</a>.  

____________

## 1. Install Prerequisites  

> **Tip**: for advice on installing the prerequisites on Windows, check out [this page](https://github.com/adaptlearning/adapt_authoring/wiki/Install-Pre-requisites-on-Windows-Systems).

The authoring tool requires the following:
* git <a href="http://git-scm.com" target="_blank">git-scm.com</a>
* Node.js <a href="http://nodejs.org/" target="_blank">nodejs.org</a>. The authoring tool supports the [current LTS release](https://github.com/nodejs/LTS) of Node.js. Node version managers, such as [nodist (Windows)](https://github.com/marcelklehr/nodist) or [nvm (OS X, Linux)](https://github.com/creationix/nvm), make it easy to switch between versions of node.
* npm <a href="https://www.npmjs.com/" target="_blank">npmjs.com</a>
* grunt-cli <a href="http://gruntjs.com/" target="_blank">gruntjs.com/getting-started</a>
* adapt-cli <a href="https://github.com/adaptlearning/adapt-cli" target="_blank">github.com/adaptlearning/adapt-cli</a>
* MongoDB <a href="http://docs.mongodb.org/manual/" target="_blank">docs.mongodb.org/manual</a>

The following is optional, but can be used to provide thumbnails for image and video assets:
* FFmpeg <a href="https://www.ffmpeg.org/index.html" target="_blank">www.ffmpeg.org/index.html</a>

For your convenience...  
`git --version`  
`node -v`  
`nodist -v`  
`nvm --version`  
`npm -v`  
`ffmpeg -version`  
`mongod --version`  
`grunt --version`  
`adapt --version`  

 


## Install Guides  
| software |download  |installation  |
|:---|:---|:---|
|<a href="http://git-scm.com" target="_blank">git</a>|<a href="http://git-scm.com/downloads" target="_blank">downloads</a>|<a href="http://git-scm.com/book/en/v2/Getting-Started-Installing-Git" target="_blank">Getting Started: Installing Git</a>|
|<a href="http://nodejs.org/" target="_blank">Node.js</a>|<a href="https://nodejs.org/en/download/releases/" target="_blank">[download](https://nodejs.org/en/download/)</a> (LTS)|installation <a href="https://github.com/joyent/node/wiki/Installation" target="_blank">on various operating systems</a> or <a href="https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager" target="_blank">with package manager</a>|
|<a href="https://github.com/marcelklehr/nodist" target="_blank">Nodist</a>|<a href="https://github.com/marcelklehr/nodist" target="_blank">download from GitHub</a>|<a href="https://github.com/marcelklehr/nodist#installation" target="_blank">installation</a>|
|<a href="https://github.com/creationix/nvm" target="_blank">NVM</a>|<a href="https://github.com/creationix/nvm" target="_blank">download from GitHub</a>|<a href="https://github.com/creationix/nvm#installation" target="_blank">installation</a>|
|<a href="https://www.npmjs.com/" target="_blank">npm</a>|bundled with Node.js|bundled with Node.js|
|<a href="http://www.mongodb.org/" target="_blank">MongoDB</a>|<a href="http://www.mongodb.org/downloads?_ga=1.242755403.854231756.1427374809" target="_blank">download</a>|<a href="http://docs.mongodb.org/manual/installation/#installation-guides" target="_blank">installation guides</a>|
|<a href="http://robomongo.org/" target="_blank">Robomongo</a>|<a href="http://robomongo.org/" target="_blank">installation packages</a>|<a href="https://github.com/paralect/robomongo" target="_blank">GitHub</a>|
|<a href="https://www.ffmpeg.org/" target="_blank">FFmpeg</a>|<a href="http://ffmpeg.zeranoe.com/builds/" target="_blank">download</a>|<a href="https://github.com/adaptlearning/adapt_authoring/wiki/Installing-FFmpeg" target="_blank">installation</a>|
|<a href="http://gruntjs.com/" target="_blank">grunt-cli</a>|<a href="http://gruntjs.com/getting-started" target="_blank">download</a>|<a href="http://gruntjs.com/getting-started#installing-the-cli" target="_blank">installation</a>|
|<a href="https://github.com/adaptlearning/adapt-cli" target="_blank">adapt-cli</a>|<a href="https://github.com/adaptlearning/adapt-cli" target="_blank">download from GitHub</a>|<a href="https://github.com/adaptlearning/adapt-cli#installation" target="_blank">installation</a>|
|<a href="https://github.com/adaptlearning/adapt_authoring" target="_blank">adapt_authoring</a>|<a href="https://github.com/adaptlearning/adapt_authoring" target="_blank">download from GitHub</a>|<a href="https://github.com/adaptlearning/adapt_authoring#installation" target="_blank">installation</a>|


To install the [Grunt](https://www.npmjs.com/package/grunt-cli) and [Adapt](https://www.npmjs.com/package/adapt-cli) Command Lines globally:  
`npm install -g grunt-cli`  
`npm install -g adapt-cli`  
  
>**Tip:**  
><a href="" target="_blank">Robomongo</a> is not required, but you might find it helpful in your work with MongoDB.

## <a name="2"></a>2. Clone the Adapt_Authoring Project

We recommend cloning the code using git (rather than just grabbing a zip), because it not only allows you to very easily pull in the latest updates non-destructively, but it also makes it easy to contribute changes back to the project! 🎁 
  
> **Note:**  
> Although it is usual to copy the Master branch of repositories on GitHub, the authoring tool is still in pre-release development and testing. The Develop branch is currently the default branch. That's the branch you want and will get using the `git clone` command below.

`git clone https://github.com/adaptlearning/adapt_authoring.git`

## <a name="3"></a>3. Run the Install Script

>**Note:**  
>It is essential that you verify that the MongoDB service has started and is running. Installation will fail if the application cannot connect to MongoDB.

Navigate to the folder where you cloned adapt_authoring and run the following command:  
`npm install`  

The following and final script will help you configure the authoring tool. Most configuration questions will appear with a default answer already in place. And most times you can just accept the default values by pressing the Enter key. **The only input you are required to provide are an email address and password for the super user account.** (The questions about the super user account is not the same as the SMTP service or the master tenant.) The super user's email address and password will be used to login to the authoring tool. 
>**Note:**  
>FFmpeg is not used by default. When the question "Will ffmpeg be used?" N for no will appear as the default. If FFmpeg is installed and you want to use it, type Y before pressing the Enter key.

>**Note:**  
>In the future the authoring tool will be able to send notifications via e-mail. Configuration questions will ask about SMTP service, SMTP username, SMTP password, and Sender email address. Because this is not yet functioning, your responses have no impact. Accept the default of "none" for the SMTP service and leave the others blank.  

Run the following command.  
`node install`  

If the script succeeds, you'll receive the following message:  
`Done, without errors.`  
And you'll be instructed to  
`Run the command 'node server' (or 'foreman start' if using heroku toolbelt) to start your instance.`  

## <a name="4"></a>4. Run the Application  
1. Verify MongoDB service is running.  

2. Run the following command.  
`node server`  
As the server starts, it will report in the terminal:  
`Server started listening on port 5000`  
If your server is listening on a different port, take note of it.  

3. Open a browser and in the address bar type:   
`localhost:5000` (If your server is listening on a different port, substitute your port for 5000.)    

When the login page appears, **enter the super user's e-mail address and password.** 