The project requires adding your GitHub and StackExchange access tokens.

# GitHub Token

1. Login to the GitHub account you want to generate a token for
2. Goto https://github.com/settings/tokens 
3. Click on generate new token and allow it `public_repo` scope

![](https://github.com/ualberta-smr/LibraryMetricScripts/blob/master/documentation/GitHubToken.png)
![](https://github.com/ualberta-smr/LibraryMetricScripts/blob/master/documentation/GitHubTokenScope.png)
![](https://github.com/ualberta-smr/LibraryMetricScripts/blob/master/documentation/GHTokenSuccess.png)

# StackOverflow Token

Visuals to help follow the official guide: https://api.stackexchange.com/docs/authentication

1. Go here https://stackapps.com/apps/oauth/register and register an app (doesn't have to be real)

    Make sure Enable Client Side OAuth Flow is checked

![](https://github.com/ualberta-smr/LibraryMetricScripts/blob/master/documentation/RegisterToStackApps.png)

### You will get 

![](https://github.com/ualberta-smr/LibraryMetricScripts/blob/master/documentation/AppDetails.png)

### The redirect uri is default if you have client side oauth flow enabled

![](https://github.com/ualberta-smr/LibraryMetricScripts/blob/master/documentation/ClientSideFlow.png)

2. Go to this url: https://stackoverflow.com/oauth?client_id="insert client id"&scope=no_expiry&redirect_uri=https://stackexchange.com/oauth/login_success and approve

![](https://github.com/ualberta-smr/LibraryMetricScripts/blob/master/documentation/ApproveApp.png)

**The url will change to: https://stackexchange.com/oauth/login_success?code="some code given to you"**

You need the code given.

3. Send a POST request to https://stackoverflow.com/oauth/access_token with parameters client_id, client_secret, code, redirect_uri:
 
curl example:

`curl -d "client_id="client id"&client_secret=<"client secret"&code="code from previous step"&redirect_uri=https://stackexchange.com/oauth/login_success" -X POST https://stackoverflow.com/oauth/access_token`

The response will be your access token
