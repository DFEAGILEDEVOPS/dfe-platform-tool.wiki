### Use the Yeoman Generator to create dotnet core openshift templates

```sh
yo dfe-platform-tool myproject myapp git@github.com:DFE-Digital/blah.git
```

Note that if you add `--scmsecret` it will add that secret to the git section of the BuildConfig which is needed for private repos. 

### Add the tools to a project

Create a dev dependency: 

```sh
npm i generator-dfe-platform-tool --save-dev
```

Create some npm commands that run the tools: 

```sh
  "scripts": {
    "ocd-scmsecret": "ls ~/.ssh/become-a-teacher_rsa | sed 's/^/ssh-privatekey=/1' | xargs ocd scmsecret  | grep '^oc' | sh",
    "ocd-create-dotnet-dbaas": "cat search-and-compare-properties.yaml dbaas-properties.yaml > dbaas.tmp ; ocd parameters -t dotnet-dbaas -c dbaas.tmp | oc process -f dotnet-dbaas.json --param-file=-  |  oc create -f - ; rm dbaas.tmp",
    "ocd-status": "oc project ; git status | fgrep 'On branch'",
    "ocd-switch": "git checkout $OCD_BRANCH ; oc project $OCD_PROJECT; git secret list | xargs rm ; git secret reveal"
  },
```

Now you can switch between branches and projects with these command: 

```sh
# branch master points at bat-development
OCD_BRANCH=master OCD_PROJECT=bat-development npm run-script ocd-switch
# branch bat-staging points at bat-staging
OCD_BRANCH=bat-staging OCD_PROJECT=bat-staging npm run-script ocd-switch
# branch bat-production points at bat-production
OCD_BRANCH=bat-staging OCD_PROJECT=bat-staging npm run-script ocd-switch
```

Check which branch and oc project you are pointing at with: 

```sh
npm run-script ocd-status
```
 
Load the bat SSH key for github into the current oc project with: 

```sh
npm run-script ocd-scmsecret
```

Run the current templates into the project. Don't forget to "git secret reveal" and check the are correct!

```sh
npm run-script ocd-create-dotnet-dbaas
```

### Create a new project with collaborators

```sh
ocd new-project someprojectname user123 user456
```

### Extract parameters from an existing oc template into properties yaml format

This command extracts the template parameters from `test/dotnet-example.json` and formats the output to be that used by `test/parameters.yaml`: 

```sh
# dump put the template prams
oc process --parameters -f test/dotnet-example.json | sed $'s/   */\t/g' \
 |  awk -F'\t' -v OFS="\t" 'NR>1{print $1  ":\n  desc: " $2 "\n  value: " $3;}'
```

### Nuke everything in the current project

TODO wrap this command with a script that asks you to confirm the name of the current project oc is logged into to prevent accidentally nuking the wrong project

```sh
# note this doesnt delete secrets - which is a good thing! - manually delete them from the webui resources section
oc get all |  awk '!/NAME/ {print $1}' | while read NAME ; \
  do oc delete $NAME; done
```