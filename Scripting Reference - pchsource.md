[Home](Home) > [Scripting Reference](Scripting Reference) > pchsource

---

# pchsource #

The **pchsource** function sets the main source file for precompiled header support. This is only used by Visual Studio.

```
pchsource "file"
```

If no source file is set, the toolset default settings will be used.

**Updated information is available on the [new Premake wiki](https://bitbucket.org/premake/premake-stable/wiki/pchsource)**.

## Applies To ##

Projects only.

## Parameters ##

*file* is the name of the source file, specified relative to the currently executing script file.

## See Also ##

[pchheader](Scripting Reference - pchheader)

## Examples ##

```
pchheader "afxwin.h"
pchsource "afxwin.cpp"
```