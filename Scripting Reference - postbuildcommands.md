[Home](Home) > [Scripting Reference](Scripting Reference) > postbuildcommands

---

# postbuildcommands #

The **postbuildcommands** function specifies shell commands to run after build is finished.

```
postbuildcommands { "commands" }
```

## Applies To ##

Solutions, projects, and configurations.

## Parameters ##

*commands* is one or more shell commands. These commands will be passed to the shell exactly as entered, including path separators and the like.

## See Also ##

 * [prebuildcommands](Scripting Reference - prebuildcommands)
 * [prelinkcommands](Scripting Reference - prelinkcommands)

## Examples ##

```
configuration "windows"
   postbuildcommands { "copy default.config bin\\project.config" }
 
configuration "not windows"
   postbuildcommands { "cp default.config bin/project.config" }
```