### Nuke everything in the current project

TODO wrap this command with a script that asks you to confirm the name of the current project oc is logged into to prevent accidentally nuking the wrong project

```sh
oc get all |  awk '!/NAME/ {print $1}' | while read NAME ; \
  do oc delete $NAME; done
```

### Add an SSH private key as `scmsecret`

You add the `become-a-teacher_rsa.pub` to the GitHub project and load the corresponding private key into the oc project with:

```sh
npm run-script dfe -- scmsecret \
  ssh-privatekey=/Users/you/.ssh/become-a-teacher_rsa | grep "^oc" | bash
```

### Create an app using a template and a properties yaml file

```sh
npm run-script dfe -- parameters \
 -t dotnet-example.json -c test/myapp-properties.yaml \
 | oc process -f test/dotnet-example.json --param-file=- |  oc create -f -
```

### Extract parameters from an existing oc template into properties yaml format

This command extracts the template parameters from `test/dotnet-example.json` and formats the output to be that used by `test/parameters.yaml`: 

```sh
# dump put the template prams
oc process --parameters -f test/dotnet-example.json | sed $'s/   */\t/g' \
 |  awk -F'\t' -v OFS="\t" 'NR>1{print $1  ":\n  desc: " $2 "\n  value: " $3;}'
```
