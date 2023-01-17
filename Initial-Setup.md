Before being able to run the project you need to configure it.

**Note: You can find the settings placeholders here: https://github.com/pticostaricags/FairPlaySocial/tree/main/src/FairPlaySocialSln/SettingsPlaceholders**

**Note: For the Android build you need to replace the DataScheme in the MsalActivity, to use your msal id.**

## Pre-Requisites
* Have an Azure Account, there are multiple ways to obtain access to Microsoft Azure
  * Visual Studio Dev Essentials Benefits: https://visualstudio.microsoft.com/dev-essentials/
  * Azure For Students: https://azure.microsoft.com/en-us/free/students/
  * Microsoft for Startups: https://www.microsoft.com/en-us/startups?rtc=1

## Setup Steps
* Install EF Core Power Tools: https://marketplace.visualstudio.com/items?itemName=ErikEJ.EFCorePowerTools
* Create an Azure SQL Server database and publish the database project
* Get Your Key from RapiApi: https://rapidapi.com/pti-costa-rica-pti-costa-rica-default/api/pti-microservices-library
* Create the Azure AD B2C Apps: https://learn.microsoft.com/en-us/aspnet/core/blazor/security/webassembly/hosted-with-azure-active-directory?view=aspnetcore-7.0
* Create a Free Azure Translator Resource
* Create a Free Azure Text Analytics Resource
* Create a Free Azure App Configuration resource and configure it with your correct values.
* Add the Azure App Configuration Connection string to the server projects secrets.json
* Get a Key From IpStack: https://ipstack.com/
* Get a Key From IpData: https://ipdata.co/
* Create a Test User in your Azure AD B2C Dev Environment
* Configure the App for Testing: https://docs.microsoft.com/en-us/azure/active-directory-b2c/add-ropc-policy?tabs=app-reg-ga&pivots=b2c-user-flow
* Configure the Tests project secrets.json with the required configuration. You can see the placeholder in the SettingsPlaceHolder folder
* In the client project, create the wwwroot/appsettings.Development.json file and add the configuration
* In the MAUI Blazor application create the appsettings file on the projects root, and add the configuration.
* Run the application
  * To run the Web Application, set "FairPlaySocial.Server" as a Startup project
  * To run the MAUI Blazor Application, set the solution to run multiple projects like this 
<img width="435" alt="image" src="https://user-images.githubusercontent.com/3481899/211892993-ced5ffa1-ae98-4404-a961-3e43cb153eaa.png">
  
**Note: When running the app from the emulators, you will need to have access from the emulator to your host machine localhost, you can use tools such as ngrok to do that. You will need to replace the key "ApiBaseUrl" in your appsettings.Development.json file**