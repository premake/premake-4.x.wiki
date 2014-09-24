[Home](Home) > [Scripting Reference](Scripting Reference) > implibextension

---

# implibextension #

The **implibextension** function specifies the import library file extension. Import libraries are generated for Windows DLL projects.

```
#!lua
implibextension ("ext")
```

By default, the toolset static library file extension will be used (**.lib** with Windows tools, **.a** with GNU tools). The **implibextension** function allows you to change this default.

## Applies To ##

Solutions, projects, and configurations.

## Parameters ##

*ext* is the new file extension, including the leading dot.

## See Also ##

 * [implibname](implibname)
 * [implibdir](implibdir)
 * [implibprefix](implibprefix)
 * [implibsuffix](implibsuffix)

## Examples ##

```
#!lua
implibextension ".mpi"
```
