### Nuke everything in the current project

```sh
oc get all |  awk '!/NAME/ {print $1}' | while read NAME ; do oc delete $NAME; done
```