[Home](Home) > [Scripting Reference](Scripting Reference) > debugdir

---

# debugdir #

The **debugdir** function sets the working directory for the integrated debugger.

```
#!lua
debugdir "path"
```

Note that this settings is not implemented for Xcode 3, which requires a per-user configuration file in order to make it work.

In Visual Studio, this file can be overridden by a per-user configuration file (such as **ProjectName.vcproj.MYDOMAIN-MYUSERNAME.user**). Removing this file (which is done by Premake's clean action) will restore the default settings.

Added in Premake 4.4.

## Applies To ##

Solutions, projects, and configurations.

## Parameters ##

*path* is the path to the working directory, relative to the currently executing script file.

## Examples ##

```
#!lua
configuration "Debug"
   debugdir "bin/debug"
```