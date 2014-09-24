[Home](Home) > [Scripting Reference](Scripting Reference) > prelinkcommands

---

# prelinkcommands #

The **prelinkcommands** function specifies shell commands to run after the source files have been compiled, but before the link step.

```
#!lua
prelinkcommands { "commands" }
```

## Applies To ##

Solutions, projects, and configurations.

## Parameters ##

*commands* is one or more shell commands. These commands will be passed to the shell exactly as entered, including path separators and the like.

## See Also ##

 * [prebuildcommands](prebuildcommands)
 * [postbuildcommands](postbuildcommands)

## Examples ##

```
#!lua
configuration "windows"
   prelinkcommands { "copy default.config bin\\project.config" }
 
configuration "not windows"
   prelinkcommands { "cp default.config bin/project.config" }
```
