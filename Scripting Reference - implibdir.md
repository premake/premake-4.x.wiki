[Home](Home) > [Scripting Reference](Scripting Reference) > implibdir

---

# implibdir #

The **implibdir** function specifies the import library output directory. Import libraries are generated for Windows DLL projects.

```
implibdir ("path")
```

By default, the generated project files will place the import library in the same directory as the compiled binary. The **implibdir** function allows you to change this location.

## Applies To ##

Solutions, projects, and configurations.

## Parameters ##

*path* is the output directory for the library, relative to the currently executing script file.

## See Also ##

 * [implibname](Scripting Reference - implibname)
 * [implibextension](Scripting Reference - implibextension)
 * [implibprefix](Scripting Reference - implibprefix)
 * [implibsuffix](Scripting Reference - implibsuffix)

## Examples ##

```
implibdir "../Libraries"
```