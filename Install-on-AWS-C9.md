AWS C9 is a IDE that sits on top of Amazon Web Services. You can use this Platform as a Service (PaaS) to host the Adapt Authoring Tool on a server that you and your team can access anywhere.

Once you have AWS C9 setup this process is perhaps even easier than installing the Authoring Tool locally as Git and Node are already pre-installed on the Development Environment. This wiki entry was based of an existing [AWS and Mongodb setup guide](https://github.com/nax3t/aws-cloud9-instructions) as well as [Stephen Harlow's](http://www.github.com/harlows) guide on [Youtube](https://www.youtube.com/watch?v=sDlwR8WMpt4).

# Create an AWS account 

- Sign up [here](https://portal.aws.amazon.com/billing/signup#/start)
- Select **Personal** for account type
- AWS requires a valid phone number for verification
- Your credit/debit card will also be charged $1 for verification purposes, the amount will be refunded after being processed
	- See [here](https://aws.amazon.com/premiumsupport/knowledge-center/aws-authorization-charges/) for more information about the charge
- Select the *Free* **Basic Plan**
	- This plan is free for 12 months with certain usage restrictions, set a date in your calender to cancel your plan if you don't want to be charged after one year
	- See more details about the free plan [here](https://aws.amazon.com/free/?sc_channel=em&sc_campaign=wlcm&sc_publisher=aws&sc_medium=em_wlcm_1d&sc_detail=wlcm_1d&sc_content=other&sc_country=global&sc_geo=global&sc_category=mult&ref_=pe_1679150_261538020)
- Sign in to the AWS console with your new account
	- It can take up to 24 hours for your account to be verified, check your email for notification
- Once logged in you'll be in the AWS dashboard
- Click the **Cloud9** link, otherwise type **cloud9** into the **AWS services** search bar and select **Cloud9 A Cloud IDE for Writing, Running, and Debugging Code**
- If your account has been verified then you will be able to select **Create environment**
- Name it **wdb** and click **Next step**
- *Leave default settings* and click **Next step** again
- Scroll down and click **Create environment**

# Install MongoDB

- Enter `touch mongodb-org-3.6.repo` into the terminal
- Now open the **mongodb-org-3.6.repo** file in your code editor (select it from the left-hand file menu) and paste the following into it then save the file:

```
[mongodb-org-3.6]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/amazon/2013.03/mongodb-org/3.6/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-3.6.asc
```

- Now run the following in your terminal:

```
sudo mv mongodb-org-3.6.repo /etc/yum.repos.d
sudo yum install -y mongodb-org
```
- Close the **mongodb-org-3.6.repo** file and press **Close tab** when prompted
- Change directories back into root ~ by entering `cd` into the terminal then enter the following commands:

```
mkdir data
echo 'mongod --dbpath=data --nojournal' > mongod
chmod a+x mongod
```

- Run `./mongod` to start the server.

# Download & install the Authoring Tool

- Open a new terminal by pressing the + icon and selecting new terminal
- Run `git clone https://github.com/adaptlearning/adapt_authoring.git` to download the Authoring Tool
- Once downloaded run `npm install` to install Node modules
- Run `node install` to install the application.
- At the *first option use port 8080* instead of 5000.
- Keep the rest of the options default
- After going through the options the Authoring Tool will install
- If everything went correctly you will receive a message confirming it was successful
- Run `node server` to start the Authoring Tool.
- Click on the Preview tab and select preview running application.
- The Authoring Tool should open in a tab next to your console. Copy the URL to a new browser if you wish to use full screen.

