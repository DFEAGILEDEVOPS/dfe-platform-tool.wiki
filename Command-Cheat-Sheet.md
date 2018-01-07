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

### Create using a template and a properties yaml file

```sh
npm run-script dfe -- parameters \
 -t dotnet-example.json -c test/myapp-properties.yaml \
 | oc process -f test/dotnet-example.json --param-file=- |  oc create -f -
```