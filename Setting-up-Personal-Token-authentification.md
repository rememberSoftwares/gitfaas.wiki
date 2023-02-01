Gitfaas uses Gitops principles to access the manifests to apply. So that it gets access to your files you must give it a way to authenticate to the remote Git server. You can either use a personal token (that can be revoked) or use ssh keys. Both will allow Gitfaas to clone the repo.  

This page will help you to install the Gitfaas's helm chart using the personal token method. Click [here](https://github.com/rememberSoftwares/gitfaas/wiki/Setting-up-SSH-authentication) if you wish to install using ssh keys instead.    

## What is a personal token ?
Personal access tokens (PATs) are an alternative to using passwords for authentication to some git servers (Github, etc). As thoses token are critical ressources we recommand that you use [Sops](https://github.com/mozilla/sops) if you intend to store the token inside the helm's chart values. More information on this at the bottom of this page.

## Create a personal token on Github

1) Go to your Github account settings (not the project settings)  
2) On the left go to "Developper settings" then "Personal access token"  
3) Click "Generate new token"  
4) In the permission sections, check the "repo" checkbox. It will auto select the children checkboxes.  
5) Click "Generate token"  
6) Save this token somewhere safe. You will have to give it to Gitfaas.  

The official Github documentation is [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token).  

## Create a personal token on Gitlab

1) In the top-right corner, select your avatar.  
2) Select Edit profile.  
3) On the left sidebar, select "Access Tokens".  
4) Enter a name and optional expiry date for the token.  
5) Select the [desired scopes](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html#personal-access-token-scopes).  
⚠️ No tests have been made with Gitlab yet. From the documentation, you shoud choose `read_repository` but this is only hypotetical for now.  
6) Select "Create personal access token".  
7) Save this token somewhere safe. You will have to give it to Gitfaas. 

The official Gitlab documentation is [here](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html)

## Install Gitfaas using the personal token

Now that you have a personal token either install Gitfaas using helm's `--set` option or edit the values.yaml file.  

**To install the helm chart using `--set`:**  
* Use --set app.git.http.personalToken="<SET_PERSONAL_TOKEN_HERE>"

Ie : `helm install gitfaas . -n gitfaas --create-namespace --set app.git.url="<YOUR_REPO_URL>" --set app.git.userName="<A_GIT_USERNAME>" --set app.git.http.personalToken="<SET_PERSONAL_TOKEN_HERE"`

**To install the helm chart while modifying the value.yaml**
* Edit the values.yaml and the key at the following path : app => git => http => personalToken
Then simply install the chart using `helm install`.  
Ie : `cd helm_chart ; helm install .` Provided that you correctly set the other settings.  

## Protect your token using Sops
As the personal token is a critical ressource and should not be leaked. We highly recommand that you use [SOPS](https://github.com/mozilla/sops). Sops is a pretty simple to setup technology that allows to encrypt values present in yaml, json, (...) but not the keys. As only the values are encrypted, you can read still easily read your configuration files.  
Sops can encrypt the whole file or only specific keys. To protect the values.yaml we would recommand this Sops settings : `--encrypted-regex  '^personalToken$|^password$'` wich will encrypt only the two critical fields.  
To install a chart that has encrypted files you can use the helm's Sops plugin :  
```
helm plugin install https://github.com/jkroepke/helm-secrets --version v3.14.0
# Then to install a chart simply add the "sercrets" keyword in all your helm commands
helm secrets install (...)

```
