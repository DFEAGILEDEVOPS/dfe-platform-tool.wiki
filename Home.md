# Welcome to the Dfe Platform Tool wiki

See the Norwegian tax office [discussion of their OAC tool](https://skatteetaten.github.io/aurora-openshift/#aoc).  

# Design Sketch

* Use git to manage all templates and configuration. A configuration management database can be adopted and integrated at a later date when the tools and templates are stable. 
* Use a hierarchical configuration approach like the ["config" JS library](https://www.npmjs.com/package/config). That library wasn't very generic so we switched to use the ["nconf"](https://www.npmjs.com/package/nconf) library. 
* A yeoman generator can create everything to launch a new webapp, microservice or r shiny app. 
* The tool can do common thing such as:
  * Manage template parameters enforcing that some are set via the platform git repo (e.g. supportable dotnet versions) and others are set via the teams repo (e.g. exact dotnet version). 
  * It can lint the parameters to warn about using things that are not up to date. For example, it can warn you to when a new version of dotnet is listed in the platform git repo. 
  * Clone applications so that upgrades can be a matter of flipping over to the latest version making it easy to flip back if there are problems.  
  * Clone applications so that upgrades can be a matter of flipping over to the latest version making it easy to flip back if there are problems.  
  * Scale down all the instance in a project or scale them back up. That way we can turn everything off on Friday in dev/test at the weekend making it trivial to turn it all back on come Monday; else put in a hold to prevent that behaviour if it is a big release weekend. 

