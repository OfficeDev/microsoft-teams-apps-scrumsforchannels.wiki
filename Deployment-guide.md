**Prerequisites**

To begin, you will need:

-   An Azure subscription where you can create the following kinds of resources:

     -  App service

     -  App service plan

     -  Bot channels registration

    -   Azure storage account

    -   Application Insights

    -   A channel in Microsoft Teams with group of members. (You can add and remove members later!)

    -   A copy of the Scrum for Channels app GitHub [repo](https://github.com/OfficeDev/microsoft-teams-apps-scrumsforchannels)
    
**Step 1: Register Azure AD applications**

Register one Azure AD applications in your tenant's directory

1.  Log in to the Azure Portal for your subscription, and go to the "App registrations" blade  [here](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps)  .
    
2.  Click on "New registration", and create an Azure AD application.
    
    -   **Name**: The name of your Teams app - if you are following the template for a default deployment, we recommend "ScrumforChannels".
    -   **Supported account types**: Select "Accounts in any organizational directory (Any Azure AD directory - Multitenant)"
    -   Leave the "Redirect URI" field blank.


       [[/Images/multitenant_registration.png|Azure AD Overview page]]

3.  Click on the "Register" button.

4.  When the app is registered, you'll be taken to the app's "Overview" page. Copy the  **Application (client) ID**; we will need it later. Verify that the "Supported account types" is set to  **Multiple organizations**.

    [[/Images/botRegistrationOverview.png|Azure AD Overview page]]

5.  On the side rail in the Manage section, navigate to the "Certificates & secrets" section. In the Client secrets section, click on "+ New client secret". Add a description (Name of the secret) for the secret and select an expiry time (As per the requirement). Click "Add".

   [[/Images/secrets.png|Azure AD Overview page]]



6.  Once the client secret is created, copy its  **Value**; we will need it later.

    At this point you have 3 unique values:

    -   Application (client) ID for the bot
    -   Client secret for the bot
    -   Directory (tenant) ID

We recommend that you copy these values into a text file, using an application like Notepad. We will need these values later.

**Step 2: Deploy to your Azure subscription**

1.  Click on the "Deploy to Azure" button below.

    [![Deploy to Azure](https://azuredeploy.net/deploybutton.png)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FOfficeDev%2Fmicrosoft-teams-apps-scrumsforchannels%2Fmaster%2FDeployment%2Fazuredeploy.json)

2.  When prompted, log in to your Azure subscription. 

3.  Azure will create a "Custom deployment" based on the ARM template and ask you to fill in the template parameters.

     [[/Images/CustomDeployment.png|Deploy to Azure]]

4.  Select a subscription and resource group.

    -   We recommend creating a new resource group.
    
    -   The resource group location MUST be in a datacenter that supports: Application Insights; Storage Account. For an up-to-date list, click  [here](https://azure.microsoft.com/en-us/global-infrastructure/services/?products=logic-apps%2Ccognitive-services%2Csearch%2Cmonitor)  , and select a region where the following services are available:
    
    -   Application Insights
    
    -   Storage Account
    

5.  Fill in the various IDs in the template:


    - **Base Resource Name**: The base resource name for e.g. contoso-scrumsforchannels
    
    - **Bot Client ID**: The application (client) ID of the Microsoft Teams Bot app (this should be the same client id created in Step 1).
    
    - **Bot Client Secret**: The client secret of the Microsoft Teams Bot app (this should be same as client secret created in Step 1).
    
    - **Tenant Id**: The tenant ID where Azure subscription is running

    - **Enable Scrum Export**: This is an optional parameter default set to false. Changing it to true will enable monthly export of scrum every 30 days which requires application permission of Files.ReadWrite.All.
    

       Make sure that the values are copied as-is, with no extra spaces. The template checks that GUIDs are exactly 36 characters.

6.  If you wish to change the app name, description, and icon from the defaults, modify the corresponding template parameters.

7.  Click on "Review+Create" to start the deployment.It will validate the parameters provided in the template .Once the validation is passed,click on create to start the deployment.

    [[/Images/Validationpassed.png|Deploy to Azure]]

8.  Wait for the deployment to finish. You can check the progress of the deployment from the "Notifications" pane of the Azure Portal. It can take more than 10 minutes for the deployment to finish.

9.  After the deployment is successful, open the deployment details blade and click on "Outputs" option visible in the navigation menu on the left and note down the mentioned values below. We will need them later in the deployment process.
       
    - BotId: This is the Microsoft Application ID for the ScrumforChannels App.
    - AppDomain: This is the base domain for the ScrumforChannels Bot.

        [[/Images/output.png|Deploy to Azure]]



**Step 3: Create the Teams app packages**

Create Teams app package: to install in channel.

1.  Open the Manifest\manifest.json file in a text editor.

2.  Change the placeholder fields in the manifest to values appropriate for your organization.

    -   [developer.name](http://developer.name/)  ([What's this?](https://docs.microsoft.com/en-us/microsoftteams/platform/resources/schema/manifest-schema#developer)  )
    -   developer.websiteUrl
    -   developer.privacyUrl
    -   developer.termsOfUseUrl

3.  Change the <<botId>> placeholder to your Azure AD application's ID from above. This is the same GUID that you entered in the template under "Bot Client ID".
    
4.  In the "validDomains" section, replace the <<appDomain>> with your Bot App Service's domain. This will be [BaseResourceName].azurewebsites.net. For example if you chose "scrumstatusbot" as the base name, change the placeholder to  [scrumstatusbot.azurewebsites.net](http://scrumstatusbot.azurewebsites.net/)  .
    
     [[/Images/Manifest.PNG|Manifest]]

7.  Create a ZIP package with the manifest.json, color.png and outline.png. The two image files are the icons for your app in Teams.
    

    -   Name this package Scrumforchannels.zip.
    -   Make sure that the 3 files are the  _top level_  of the ZIP package, with no nested folders.

**Step 4: Run the apps in Microsoft Teams**

1.  If your tenant has sideloading apps enabled, you can install your app by following the instructions  [here](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/apps/apps-upload#load-your-package-into-teams)
2.  You can also upload it to your tenant's app catalog, so that it can be available for everyone in your tenant to install. See  [here](https://docs.microsoft.com/en-us/microsoftteams/tenant-apps-catalog-teams)
3. Install the Scrum for Channels App (the Scrums for Channels app.zip package) to your channel.

## Troubleshooting
Please see our [Troubleshooting](https://github.com/OfficeDev/microsoft-teams-apps-scrumsforchannels/wiki/Troubleshooting) page.