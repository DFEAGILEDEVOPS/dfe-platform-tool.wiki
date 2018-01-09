# Welcome to the Dfe Platform Tool wiki

## What? 

We want to Automated All The Things (tm) and have template driven self-service devops on a techops supported platform. 

## Why?

We are using product sets (VSTS, OCP, and Azure) that have a lot of features that can be used in many different ways. The [docs explain](http://kalbir-dfe-demo.readthedocs.io/en/latest/platform.html#dfe-platform-tools) that best practice, standardization, and automation is about subsetting all the possible things down into a set of good enough choices that can be iterated upon. 

See the Norwegian tax office [discussion of their OAC tool](https://skatteetaten.github.io/aurora-openshift/#aoc).

# Design Sketch

* Use git to manage all templates and configuration. A configuration management database can be adopted and integrated at a later date when the tools and templates are stable. 
* Use a hierarchical configuration approach like the ["config" JS library](https://www.npmjs.com/package/config). That library wasn't very generic so we switched to use the ["nconf"](https://www.npmjs.com/package/nconf) library. 
* A yeoman generator can create everything to launch a new webapp, microservice or r shiny app. 

# Desired Features 

This is an early work in progress list: 

  * Manage template parameters enforcing that some are set via the platform git repo (e.g. supportable dotnet versions) and others are set via the teams repo (e.g. exact dotnet version). 
  * Run templates from parameters held in github and at the same time create git tags for the configuration so that it is easy to rollback. Also a .history file of what commands were run so that its easy to understand configuration as thought it is code. 
  * Validate template parameters to warn about using things that are not up to date. For example, it can warn you to when a new version of dotnet is listed in the platform git repo. 
  * Clone applications so that upgrades can be a matter of flipping over to the latest version making it easy to flip back if there are problems.  
  * Tag and promote versions of config and apps between environments driven by the VSTS release workflow. 
  * Scale down all the instance in a project or scale them back up. That way we can turn everything off on Friday in dev/test at the weekend making it trivial to turn it all back on come Monday; else put in a hold to prevent that behavior if it is a big release weekend. 

# iFAQ

* How are these tools built? 
  * http://blog.npmjs.org/post/118810260230/building-a-simple-command-line-tool-with-npm
  * http://yeoman.io/authoring/
* Why use JavaScript for the tool?
  * JavaScript is the 2nd language of ASP.NET so all the tooling is included C# dotnet core installations. For accessibility reasons we tend not to use a lot of JavaScript our apps yet it is used for progressive enhancement e.g. add a google map to the page next to an address only if JavaScript is enabled. 
  * JavaScript is now the lingua franca of web development so there are a huge number of libraries and tools available.  
* Who maintains the tool, templates or the configuration?
  1. Techops (the platform team) will control some configuration parameters (supported dotnet versions, validation rules that platform best practices are not being violated) 
  1. Developer communities will control the templates. For example, there can be an r shiny web dashboard template for the data scientists.  There can also be a C# microservices template for the school's teams. Other templates can be created as needs are discovered (e.g. a Drupal template for future microsites). 
  1. The tool will have shared ownership. Developers, devops engineers and techops will have scripting skills at a level that can make enhancements to the tool or the configuration and templates that drive it. 