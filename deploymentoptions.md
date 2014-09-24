[Home](Home) > [Scripting Reference](Scripting Reference) > deploymentoptions

---

# deploymentoptions #

The **deploymentoptions** function passes arguments directly to the deployment tool command line without translation.

```
#!lua
deploymentoptions { "options" }
```

If a project includes multiple calls to **deploymentoptions** the lists are concatenated, in the order in which they appear in the script.

Deployment options are currently only supported for Xbox 360 targets.

## Applies To ##

Solutions, projects, and configurations.

## Parameters ##

*options* is a list of deployment tools flags and options.