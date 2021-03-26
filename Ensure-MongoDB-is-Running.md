> **NOTE**: MongoDB is an independent third-party tool utilized by the Adapt authoring tool. Latest updates to the tool may not be reflected in this article. Consult  [Mongo's official documentation](https://docs.mongodb.com/manual/administration/install-community/) if the following tips fail to produce the intended results.  

MongoDB must be running in order to complete the [installation of the authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki) and for the [authoring tool to run](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-the-Authoring-Tool#5-run-the-application).

* [To verify MongoDB is running on a Mac](#To-verify-MongoDB-is-running-on-a-Mac)  
* [To verify MongoDB is running on a PC](#To-verify-MongoDB-is-running-on-a-PC)
* [To verify MongoDB is running on GNU/Linux](#To-verify-MongoDB-is-running-on-GNULinux)

## To verify MongoDB is running on a Mac  
Open Activity monitor (search for Activity monitor in the spotlight search bar). If Mongo is
running, you will see it listed as highlighted in blue shown below:  
<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/adapt_authoring/images/mongo-activity-monitor.png" alt="activity monitor showing service mongod">  

Open up a terminal window and verify the Mongodb service has started by running the
command:  
`brew services list`  

If `mongodb` is running, it will return a status of **started** as follows:  
<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/adapt_authoring/images/mongo-brew-services-started.png" style="max-width:670px" alt="terminal showing mongodb-communit2 with status started">  

If `mongodb` is not running, it will return a status of **stopped** as follows:  
<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/adapt_authoring/images/mongo-brew-services-stopped.png" style="max-width:670px" alt="terminal showing mongodb-community with status stopped">   

To start the mongo service run this command:  
`brew services start mongodb-community`  
> **NOTE:** "mongodb-community" is the version used throughout the examples on this page. Change this in the command to match the name of the version that you installed.  
<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/adapt_authoring/images/mongo-brew-services-started-report.png" style="max-width:670px" alt="terminal showing report from the successful start command">

If you run into errors, consult the official Mongo documentation [Install MongoDB Community Edition on macOS](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/). 

## To verify MongoDB is running on a PC   
Open the Task Manager. Click on the Services tab and look for MongoDB. If MongoDB is running, it will be reported in Status column as follows:    
<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/adapt_authoring/images/mongo-window-services-running.png" alt="services showing MongoDB with status running">  

If MongoDB is not running, open up a command line window. Enter the following (make sure that it accurately reflects your path to mongo.exe--change it if necessary):
`"C:\Program Files\MongoDB\Server\4.4\bin\mongo.exe"`  
<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/adapt_authoring/images/mongo-window-mongo-exe-cmd.png" alt="">  
Run the executable file by pressing the Enter key.  
The command line report should indicate a session has started similar to this:  
<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/adapt_authoring/images/mongo-window-mongo-exe-started.png" alt="command console report after running the exe file">  

Warnings may be reported. Warnings are not the same as errors. In most cases warnings may be ignored. If the command line reports errors, consult the official Mongo documentation [Install MongoDB Community Edition on Windows](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/) to reinstall or to troubleshoot your error.

## To verify MongoDB is running on GNU/Linux

On Debian and Ubuntu systems, the `mongod` service can be started and its status checked with a couple simple commands, one of which may require root user privileges, depending on your setup.

With a terminal window open, enter the following command to start the service:
```
sudo systemctl start mongod.service
```
If the service has been started successfully, you won't see any further output on the terminal. Verify the service is running:

```
systemctl status mongod.service
```
<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/adapt_authoring/images/linux-mongod-status.png" alt="terminal showing mongod service status">

To make things easier, you can *enable* the service so that it starts automatically after every boot:
```
sudo systemctl enable mongod.service
```
<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/adapt_authoring/images/linux-mongod-enable.png" alt="terminal showing output after enabling mongod service">

Finally, verify the service is both running and enabled:

```
systemctl status mongod.service
```
<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/adapt_authoring/images/linux-mongod-status-enabled.png" alt="terminal showing status of enabled and active mongod service">

For more information and troubleshooting guides, consult the official MongoDB documentation:
- [Run MongoDB Community Edition](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-debian/#run-mongodb-community-edition)
- [Troubleshoot Ubuntu Installation](https://docs.mongodb.com/manual/reference/installation-ubuntu-community-troubleshooting/)