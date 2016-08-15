# BOT-ified Salesforce: Facebook BOT integration
![Create New App](imagegit/a.png) <br>
##Configuring Facebook BOT Application

###Basics

Facebook provides two type of interfaces: “Message Us” &amp; “Send to Messenger”.

* “Message Us” - interface lets customer to start interaction with company
* “Send to Messenger” - allow company to proactively initiate discussion.

###Customer Matching in Salesforce/CRM application
This can be done based on Phone number or Facebook recipient ID. If you are considering
to use Facebook recipient ID then please consider the fact that it can be unique under just
one Facebook BOT, so if company has multiple Facebook BOTs they cannot find same
recipient ID in Salesforce.

Steps of configuration on Facebook Messenger platform:

**1. Create Facebook App and Page**

    a. Navigate to developer.facebook.com/apps<br>
    b. Add a New App<br>
![Create New App](imagegit/1.png)
<br>
    c. Create Facebook Page for BOT <br>
    d. Navigate to App dashboard and add product “Messenger” <br>
![Create New App](imagegit/2.png)<br>

**2. Configure WebHook**

    a. Under Messenger Settings click “Setup Webhook” <br>
![Create New App](imagegit/3.png) <br>
    b.	Provide following  details <br>
          i. Callback URL – This URL is going to be our Heroku app URL. It’s going to look like <br>               https://xyx.herokuapp.com/facebook where xyx is your heroku app name. <br>
          You can create Heroku app using the GIT repository developed with this white paper.<br>
          https://github.com/forceJai/Salesforce-Facebook-BOTS/tree/master/FBBotsSFDC <br>

         ii. Under Verify token provide the value mentioned in the NodeJS app. <br>
       ![Create New App](imagegit/b.png) <br>