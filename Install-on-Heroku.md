TODO: NEEDS FINISHING
---
These instructions are incomplete and in some places invalid. Do not attempt to use these instructions in their current state.

Heroku offer cloud hosting for Node.js applications.

# Install prerequisites

In this step you will install the Heroku Toolbelt. This provides you access to the Heroku Command Line Interface (CLI), which can be used for managing and scaling your applications and add-ons. A key part of the toolbelt is the heroku local command, which can help in running your applications locally.
Download Heroku Toolbelt at https://devcenter.heroku.com/articles/heroku-cli. 
Once installed, you can use the heroku command from your command shell.
Log in using the email address and password you used when creating your Heroku account:

```bash
$ heroku login
Enter your Heroku credentials.
Email: zeke@example.com
Password:
```

Authenticating is required to allow both the heroku and git commands to operate.
Before you continue, check that you have you have the prerequisites installed properly. Type each command below and make sure it displays the version you have installed. (Your versions might be different from the example.) If no version is returned, go back to the introduction of this tutorial and install the prerequisites.
All of the following local setup will be required to complete the “Declare app dependencies” and subsequent steps.
This tutorial will work for any version of Node greater than 4 or so - check that it’s there:

```bash
$ node -v
v5.9.1
npm is installed with Node, so check that it’s there. If you don’t have it, install a more recent version of Node:
$ npm -v
3.7.3
Now check that you have git installed. If not, install it and test again.
$ git --version
git version 2.2.1
```
# Add a MongoDB service

# Get the authoring tool code 
In this step, you will prepare a simple application that can be deployed.
Execute the following commands to clone the sample application:

```bash
$ git clone https://github.com/heroku/node-js-getting-started.git
$ cd node-js-getting-started
```

You now have a functioning git repository that contains a simple application as well as a package.json file, which is used by Node’s dependency manager.

# Deploy the Heroku app

In this step you will deploy the app to Heroku.
Create an app on Heroku, which prepares Heroku to receive your source code.

```bash
$ heroku create
Creating sharp-rain-871... done, stack is cedar-14
http://sharp-rain-871.herokuapp.com/ | https://git.heroku.com/sharp-rain-871.git
Git remote heroku added
```

When you create an app, a git remote (called heroku) is also created and associated with your local git repository.
Heroku generates a random name (in this case sharp-rain-871) for your app, or you can pass a parameter to specify your own app name.
Now deploy your code:

```bash
$ git push heroku master
Counting objects: 343, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (224/224), done.
Writing objects: 100% (250/250), 238.01 KiB, done.
Total 250 (delta 63), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:
remote:
remote: -----> Node.js app detected
remote:
remote: -----> Creating runtime environment
remote:
remote:        NPM_CONFIG_LOGLEVEL=error
remote:        NPM_CONFIG_PRODUCTION=true
remote:        NODE_MODULES_CACHE=true
remote:
remote: -----> Installing binaries
remote:        engines.node (package.json):  5.9.1
remote:        engines.npm (package.json):   unspecified (use default)
remote:
remote:        Downloading and installing node 5.9.1...
remote:        Using default npm version: 2.7.4
       ....
remote: -----> Build succeeded!
remote:        ├── ejs@2.4.1
remote:        └── express@4.13.3
remote:
remote: -----> Discovering process types
remote:        Procfile declares types -> web
remote:
remote: -----> Compressing... done, 9.4MB
remote: -----> Launching... done, v8
remote:        http://sharp-rain-871.herokuapp.com deployed to Heroku
To https://git.heroku.com/nameless-savannah-4829.git
 * [new branch]      master -> master
The application is now deployed. Ensure that at least one instance of the app is running:
$ heroku ps:scale web=1
```

# Install the authoring tool