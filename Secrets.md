# Secrets In Git

We treat config like code and put it under source control in git. Some configuration is confidential such as database login details. To deal with this we encrypt the confidential config files using the tool [git-secret](http://git-secret.io). This uses the [gpg](https://www.gnupg.org) public key encryption tool. This means you need to install both gpg and git-secret. On macos you can install them with `brew install git-secret`. 

The confidential file is first added to the `.gitignore` list so that it is never added into source control: 

`echo do_not_commit_me >> .gitignore`

Only when the file is listed in `.gitignore` can you then added it to the list of secret files: 

`git secret add do_not_commit_me`

You then encrypt it with the hide command: 

`git secret hide`

Which creates an encrypted version of the file such as `do_not_commit_me.secret`. You then add that file to git and commit it. You also need to commit the changes to `.gitignore` and any changed files under the folder `.gitsecret/` that will be listed as modified when you run the command `git status`. 

You will not be able to decrypt the file unless you have the private key that matches a public key used to encrypt the file key. See the git-secret and gpg documentation as to how to import a public key and so that you can then use `git secret tell someone@the.office.uk` to change the files in the folder `.gitsecret/` such that they will be able to run `git secret reveal` to unencrypt the files. 

# Database Secrets & API Secrets

One of the principles of [12-factor applications](https://12factor.net/) is to "Store config in the environment". This allows us to create many environments easily and move software releases through them. We don't want the application itself to know about the which configuration to use when. Instead, we want it to reference environment variables by name and manage the values that are assigned to those variables independently. That way changing database connection details (such as doing a password reset) can happen without changing the code deployed in a given environment. 

We use OpenShift templates to manage the loading of secret values into a given application. Applications run inside pods. We may be running many pods for scale and resilience. Here is a quick run through of a template: 

1. The database password is passed in as a [required parameter](https://github.com/DFEAGILEDEVOPS/dfe-platform-tool/blob/8a358c85c1f0d0775c6823454da2e65457710920/test/dotnet-dbaas.json#L421)
1. The parameter is [loaded into an OpenShift secret](https://github.com/DFEAGILEDEVOPS/dfe-platform-tool/blob/8a358c85c1f0d0775c6823454da2e65457710920/test/dotnet-dbaas.json#L32)
1. The secret value is referenced in the [env section of the deployment](https://github.com/DFEAGILEDEVOPS/dfe-platform-tool/blob/8a358c85c1f0d0775c6823454da2e65457710920/test/dotnet-dbaas.json#L229) using a key that the code will load from the environment. 

This means that every time a pod is deployed the secret will be passed from the environment unique to the project. Pods will only pick up changes to environment variables when they are created. This means that to change a secret you delete the secret, recreate it, and bounce the pods. 