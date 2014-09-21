[Home](Home) > [Scripting Reference](Scripting Reference) > pchheader

---

# pchheader #

The **pchheader** function specifies the #include form of the precompiled header file name.

```
#!lua
pchheader ("name.h")
```

See [Using Precompiled Headers][1] for more information.

If no header file is set, the toolset default settings will be used.


## Parameters ##

*name.h* is the name of the precompiled header, *as it is specified in the #include statements of the project source code. If your source code includes the header like this:

```
#!c
#include "myproject.h"
```

...specify the header in your script like this, even if the file itself is located on a different path relative to the project (and presumably found at compile time via the include file search paths):

```
#!lua
pchheader "myproject.h"
```

## Applies To ##

Project configurations.

## Availability ##

Premake 4.0 and up.

## See Also ##

 * [Using Precompiled Headers][1]
 * [pchsource][2]


[1]: /premake/premake-stable/wiki/Using%20Precompiled%20Headers
[2]: /premake/premake-stable/wiki/pchsource