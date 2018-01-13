# Secrets In Git

We treat config like code and put it under source control in git. Some configuration is confidential such as database login details. To deal with this we encrypt the confidential config files using the tool [git-secret](http://git-secret.io). This uses the [gpg](https://www.gnupg.org) public key encryption tool. This means you need to install both gpg and git-secret. With MacOS you can install them with `brew install git-secret`. 

The confidential file is first added to the `.gitignore` list so that it is never added into source control: 

`echo do_not_commit_me >> .gitignore`

Only when the file is listed in `.gitignore` can you then add it to the list of secret files: 

`git secret add do_not_commit_me`

Warning: As a safety mechanism to prevent you ever committing a confidential file the `git secret` commands will always check the `.gitignore` list and ignore any files not in the list. You will simply be told that the number of files added is 0 if you forget to add the confidential file into the ignored list. 

You then encrypt it with the hide command: 

`git secret hide`

Which creates an encrypted version of the file such as `do_not_commit_me.secret`. You then add that file to git and commit it. You also need to commit the changes to `.gitignore` and any changed files under the folder `.gitsecret/` that will be listed as modified when you run the command `git status`. 

When someone else pulls down the `do_not_commit_me.secret` and the files under `.gitsecret/` they decrypt all the hidden files with the command: 

`git secret reveal`

This will decrypt all the secret files creating the original ones locally. As the `.gitignore` file will have been updated there is no risk of the person who recreated the confidential file locally accidentally committing them. 

You will not be able to decrypt the file unless you have the private key that matches a public key used to encrypt the file master key. See the git-secret and gpg documentation as to how to import someone else's public key and so that you can then use `git secret tell someone@the.office.uk` to change the files in the folder `.gitsecret/` such that they will be able to `git secret reveal` all the files.  

# Database Secrets & API Secrets

One of the principles of [12-factor applications](https://12factor.net/config) is to "Store config in the environment". This allows us to create many environments easily and move software releases through them. We don't want the application itself to know about which configuration to use when. Instead, we want it to reference environment variables by name and manage the values that are assigned to those variables independently. That way changing database connection details (such as doing a password reset) can happen without changing the software release deployed in a given environment.

We can store them in Git and even the same got repository of the code we need to make the code blind to the organisation of the environment configuration. The code should simply load value by name such as `DATABASE_PASSWORD`. We can then have branches of the code that all use that variable to connect to the database but the projects that run the code will supply the value. That way the same code can be promoted through environments to live using different databases. 

OpenShift stores confidential information is loaded into a [Secret](https://docs.openshift.com/online/dev_guide/secrets.html). The value of the secret is then referenced in the object that creates the pods that run the application. The pod then sets the project-specific value of the secret as an environment variable ("env var") with the correct key such as `DATABASE_PASSWORD`. We use OpenShift templates to define applications and the way that they are deployed, run and accessed. Here is a quick run through of a template that shows how a database password is set-up in a working template:  

1. The database password is passed in as a [required parameter](https://github.com/DFEAGILEDEVOPS/dfe-platform-tool/blob/8a358c85c1f0d0775c6823454da2e65457710920/test/dotnet-dbaas.json#L421)
1. The parameter is [loaded into an OpenShift secret](https://github.com/DFEAGILEDEVOPS/dfe-platform-tool/blob/8a358c85c1f0d0775c6823454da2e65457710920/test/dotnet-dbaas.json#L32)
1. The secret value is referenced in the [env section of the deployment](https://github.com/DFEAGILEDEVOPS/dfe-platform-tool/blob/8a358c85c1f0d0775c6823454da2e65457710920/test/dotnet-dbaas.json#L229) using a key that the code will load from the environment. 

As pods are immutable they will only pick up changes to env vars when they are created. This means that to change a secret you delete the secret, recreate it, and then bounce the pods. You can see the env vars by logging into the web console and viewing the Configuration tab of a given pod. You can also click on the Terminal tab of any pod to get a shell then run the command `env` within the pod to see all the environment variables which will include those passed as configuration but also a very large number of additional variables that are automatically managed by OpenShift such as the deployment number and source commit that is associated with the code deployed into the pod. 