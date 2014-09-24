[Home](Home) > [Scripting Reference](Scripting Reference) > includedirs

---

# includedirs #

The **includedirs** function specifies the include file search paths.

```
#!lua
includedirs { "paths" }
```

If a project includes multiple calls to **includedirs** the lists are concatenated, in the order in which they appear in the script.

## Applies To ##

Solutions, projects, and configurations.

## Parameters ##

*paths* specifies a list of include file search directories. Paths should be specified relative to the currently running script file.

## Examples ##

Define two include file search paths.

```
#!lua
includedirs { "../lua/include", "../zlib" }
```

You can also use wildcards to match multiple directories. The * will match against a single directory, ** will recurse into subdirectories as well.

```
#!lua
includedirs { "../includes/**" }
```