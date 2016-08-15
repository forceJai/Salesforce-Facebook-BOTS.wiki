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
![Create New App](imagegit/4.png) <br>

**3.Get the Page Access Token**

         a.Navigate to Token Generation tab, Select page, token will be generated. Keep the token in saved file, you need this token in NodeJS app. <br>
![Create New App](imagegit/5.png) <br>

**4.Subscribe the Page in Webhook by selecting the Page**

You can also refer facebook documentation for details [here](https://developers.facebook.com/docs/messenger-platform).<br>

##Creating Salesforce Connected App

**1. In Setup, Create -> Apps -> Connected Apps <br>**
**2. In the Connected Apps section, click New, and define the Connected App as follows: <br>**

      a. Connected App Name: REST_API <br>
      b. API Name: REST_API <br>
      c. Contact Email: enter your email address <br>
      d. Enabled OAuth Settings: Checked <br>
      e. Callback URL: http://localhost:8200/oauthcallback.html (You'll change this later) <br>
      f. Selected OAuth Scopes: Full Access (full) <br>
      g. Click Save <br>

![Create New App](imagegit/6.png) <br>

##Develop Nodejs BOT engine and deploy it in Heroku

**1. Node application has following dependencies**

      a. Express <br>
      b. body-parser <br> 
      c. nforce <br>
      d. request <br>
      e. cookie-parser <br>
      f. cookie-session <br>
      g. express-session <br>
      h. promise <br>
![Create New App](imagegit/7.png) <br>

**2. Create Nodejs project in eclipse **

![Create New App](imagegit/8.png) <br>

**3. BOT application has 4 Javascript file **

      a. Bot.js – Acting as Express server. <br>
![Create New App](imagegit/9.png) <br>

      b. FB_webhook.js – It performs following function 
              i. WEBHOOK to facebook 
             ii. Respond to Messenger request 
            iii. Set the response template 

![Create New App](imagegit/10.png) <br>

      c. SF_API.js 
              i. Use nforce to integrate with salesforce <br>
             ii. Provide Salesforce information to BOT engine <br>
      d. SetTemplate.js
              i. Format the Salesforce data into Facebook required format

![Create New App](imagegit/11.png) <br>

       e. Final project structure will be 

![Create New App](imagegit/12.png) <br>

**4. Heroku  Application configuration:**

      a. Navigate to Settings and config variables, create following variables <br>

              i. FB_TOKEN – Facebook Page Token from settings <br>
             ii. SF_CONSUMER_KEY- Salesforce Consumer Key of Connected App <br>
            iii. SF_CONSUMER_SECRET-Consumer Secret of your Salesforce Connected App <br>
             iv. SF_PASSWORD- Salesforce password <br>
              v. SF_USER- Salesforce username <br>

![Create New App](imagegit/13.png) <br>
