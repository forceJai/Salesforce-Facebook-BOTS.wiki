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

    a. Navigate to developer.facebook.com/apps
    b. Add a New App
![Create New App](imagegit/1.png)
<br>
    c. Create Facebook Page for BOT
    d. Navigate to App dashboard and add product “Messenger” 
![Create New App](imagegit/2.png)<br>

**2. Configure WebHook**

    a. Under Messenger Settings click “Setup Webhook” 
![Create New App](imagegit/3.png) <br>

    b.	Provide following  details <br>

          i. Callback URL – This URL is going to be our Heroku app URL. It’s going to look like                https://xyx.herokuapp.com/facebook where xyx is your heroku app name. 
          You can create Heroku app using the GIT repository developed with this white paper.
          https://github.com/forceJai/Salesforce-Facebook-BOTS/tree/master/FBBotsSFDC 

         ii. Under Verify token provide the value mentioned in the NodeJS app. 

![Create New App](imagegit/b.png) <br>

![Create New App](imagegit/4.png) <br>

**3.Get the Page Access Token**

         a.Navigate to Token Generation tab, Select page, token will be generated. Keep the token in saved file, you need this token in NodeJS app. <br>
![Create New App](imagegit/5.png) <br>

**4.Subscribe the Page in Webhook by selecting the Page**

You can also refer facebook documentation for details [here](https://developers.facebook.com/docs/messenger-platform).<br>

##Creating Salesforce Connected App

**1. In Setup, Create -> Apps -> Connected Apps ** <br>
**2. In the Connected Apps section, click New, and define the Connected App as follows:**

      a. Connected App Name: REST_API 
      b. API Name: REST_API 
      c. Contact Email: enter your email address 
      d. Enabled OAuth Settings: Checked 
      e. Callback URL: http://localhost:8200/oauthcallback.html (You'll change this later) 
      f. Selected OAuth Scopes: Full Access (full) 
      g. Click Save

![Create New App](imagegit/6.png) <br>

##Develop Nodejs BOT engine and deploy it in Heroku
[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)

If this button is not working please use Heroku deploy button from Readme file in repository.

**1. Node application has following dependencies**

      a. Express 
      b. body-parser  
      c. nforce 
      d. request 
      e. cookie-parser 
      f. cookie-session 
      g. express-session 
      h. promise 
![Create New App](imagegit/7.png) <br>

**2. Create Nodejs project in eclipse**

![Create New App](imagegit/8.png) <br>

**3. BOT application has 4 Javascript file**

      a. Bot.js – Acting as Express server. 
![Create New App](imagegit/9.png) <br>

      b. FB_webhook.js – It performs following function 
              i. WEBHOOK to facebook 
             ii. Respond to Messenger request 
            iii. Set the response template 

![Create New App](imagegit/10.png) <br>

      c. SF_API.js 
              i. Use nforce to integrate with salesforce 
             ii. Provide Salesforce information to BOT engine 
      d. SetTemplate.js
              i. Format the Salesforce data into Facebook required format

![Create New App](imagegit/11.png) <br>

       e. Final project structure will be 

![Create New App](imagegit/12.png) <br>

**4. Heroku  Application configuration:**

      a. Navigate to Settings and config variables, create following variables <br>

              i. FB_TOKEN – Facebook Page Token from settings 
             ii. SF_CONSUMER_KEY- Salesforce Consumer Key of Connected App 
            iii. SF_CONSUMER_SECRET-Consumer Secret of your Salesforce Connected App 
             iv. SF_PASSWORD- Salesforce password 
              v. SF_USER- Salesforce username 

![Create New App](imagegit/13.png) <br>
