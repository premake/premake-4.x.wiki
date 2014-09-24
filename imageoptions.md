[Home](Home) > [Scripting Reference](Scripting Reference) > imageoptions

---

# imageoptions #

The **imageoptions** function passes arguments directly to the image tool command line without translation.

```
#!lua
imageoptions { "options" }
```

If a project includes multiple calls to **imageoptions** the lists are concatenated, in the order in which they appear in the script.

Image options are currently only supported for Xbox 360 targets.

## Applies To ##

Solutions, projects, and configurations.

## Parameters ##

*options* is a list of image tools flags and options.