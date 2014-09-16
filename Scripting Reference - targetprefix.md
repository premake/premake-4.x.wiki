[Home](Home) > [Scripting Reference](Scripting Reference) > targetprefix

---

# targetprefix #

The **targetprefix** function specifies the file name prefix for the compiled binary target.

```
targetprefix ("prefix")
```

By default, the system naming convention will be used: a "lib" prefix for POSIX libraries (as in **libMyProject.so**), and no prefix elsewhere. The **targetprefix** function allows you to change this default.

## Applies To ##

Solutions, projects, and configurations.

## Parameters ##

*prefix* is the new file name prefix.

## See Also ##

 * [targetname](Scripting Reference - targetname)
 * [targetdir](Scripting Reference - targetdir)
 * [targetextension](Scripting Reference - targetextension)
 * [targetsuffix](Scripting Reference - targetsuffix)

## Examples ##

```
targetprefix "plugin"
```

The prefix may also be set to an empty string for no prefix.

```
targetprefix ""
```
