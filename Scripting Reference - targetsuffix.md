[Home](Home) > [Scripting Reference](Scripting Reference) > targetsuffix

---

# targetsuffix #

The **targetsuffix** function specifies a file name suffix for the compiled binary target.

```
targetsuffix ("suffix")
```

## Applies To ##

Solutions, projects, and configurations.

## Parameters ##

*suffix* is the new filename suffix.

## See Also ##

 * [targetname](Scripting Reference - targetname)
 * [targetdir](Scripting Reference - targetdir)
 * [targetextension](Scripting Reference - targetextension)
 * [targetprefix](Scripting Reference - targetprefix)

## Examples ##

```
-- Add "-d" to debug versions of files
configuration "Debug"
   targetsuffix "-d"
```
