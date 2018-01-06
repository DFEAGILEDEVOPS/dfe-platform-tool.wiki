This command extracts the template parameters from `test/dotnet-example.json` and formats the output to be that used by `test/parameters.yaml`: 

```sh
# dump put the template prams
oc process --parameters -f test/dotnet-example.json | sed $'s/   */\t/g' |  awk -F'\t' -v OFS="\t" 'NR>1{print $1  ":\n desc: " $2 "\n value: " $3;}'
```
