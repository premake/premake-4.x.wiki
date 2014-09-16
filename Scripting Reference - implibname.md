[Home](Home) > [Scripting Reference](Scripting Reference) > implibname

---

# implibname #

The **implibname** function specifies the import library base file name. Import libraries are generated for Windows DLL projects.

```
implibname ("name")
```

By default, the target name will be used as the import library file name. The **implibname** function allows you to change this default.

## Applies To ##

Solutions, projects, and configurations.

## Parameters ##

*name* is the new base file name.

## See Also ##

 * [implibdir](Scripting Reference - implibdir)
 * [implibextension](Scripting Reference - implibextension)
 * [implibprefix](Scripting Reference - implibprefix)
 * [implibsuffix](Scripting Reference - implibsuffix)

## Examples ##

```
implibname "mytarget"
```