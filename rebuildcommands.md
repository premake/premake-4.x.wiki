The **rebuildcommands** function specifies one or more shell commands to be executed to rebuild a [Makefile project](Makefile Projects).

```
#!lua

rebuildcommands { "commands" }
```

### Parameters ###

*commands* specifies a list of one or more shell commands to be executed. The commands may use tokens.

### Applies To ###

[Makefile projects](Makefile Projects)

### Availability ###

Premake 5.0 or later.

## Examples ##

Use a [Makefile project](Makefile Projects) to execute an external makefile.

```
#!lua

solution "MySolution"
   configurations { "Debug", "Release" }

project "MyProject"
   kind "Makefile"

   buildcommands { 
      "make %{cfg.buildcfg}"
   }

   rebuildcommands { 
      "make %{cfg.buildcfg} rebuild"
   }

   cleancommands {
      "make clean %{cfg.buildcfg}"
   }

```

## See Also ##

* [Custom Build Commands](Custom Build Commands)
* [Makefile Projects](Makefile Projects)
* [buildcommands](rebuildcommands)
* [buildmessage](buildmessage)
* [buildoutputs](buildoutputs)
* [cleancommands](cleancommands)
