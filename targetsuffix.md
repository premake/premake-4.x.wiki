[Home](Home) > [Scripting Reference](Scripting Reference) > targetsuffix

---

# targetsuffix #

The **targetsuffix** function specifies a file name suffix for the compiled binary target.

```
#!lua
targetsuffix ("suffix")
```

## Applies To ##

Solutions, projects, and configurations.

## Parameters ##

*suffix* is the new filename suffix.

## See Also ##

 * [targetname](targetname)
 * [targetdir](targetdir)
 * [targetextension](targetextension)
 * [targetprefix](targetprefix)

## Examples ##

```
#!lua
-- Add "-d" to debug versions of files
configuration "Debug"
   targetsuffix "-d"
```
