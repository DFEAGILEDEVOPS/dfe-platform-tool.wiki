### Nuke everything in the current project

TODO wrap this command with a script that asks you to confirm the name of the current project oc is logged into to prevent accidentally nuking the wrong project

```sh
oc get all |  awk '!/NAME/ {print $1}' | while read NAME ; do oc delete $NAME; done
```