# BOT-ified Salesforce: Facebook BOT integration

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

1. Create Facebook App and Page

    a. Navigate to developer.facebook.com/apps<br>
    b. Add a New App<br>
![Create New App](imagegit/1.png)
<br>
    c. Create Facebook Page for BOT <br>
    d. Navigate to App dashboard and add product “Messenger” <br>
![Create New App](imagegit/2.png)<br>

2.Configure WebHook

    a.Under Messenger Settings click “Setup Webhook” <br>
![Create New App](imagegit/3.png)<br>
