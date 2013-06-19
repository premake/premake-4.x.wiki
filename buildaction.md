The **buildaction** function specifies how a file or set of files should be treated during the compilation process. It is usually paired with a configuration filter to select a file set. If no build action is specified for a file a default action will be used, based on the file's extension.

```
#!lua
buildaction ("action")
```

Build actions are currently only supported for C# projects, and will be ignored for other project types.

### Parameters ###

*action* is one of

| Action      | Description                                                           |
|-------------|-----------------------------------------------------------------------|
| Compile     | Treat the file as source code; compile and link it.                   |
| Component   | Treat the source file as [a component][1], usually a visual control.  |
| Copy        | Copy the file to the target directory.                                |
| Embed       | Embed the file into the target binary as a resource.                  |
| Form        | Treat the source file as visual (Windows) form.                       |
| None        | Do nothing with this file.                                            |
| UserControl | Treat the source file as [visual user control][2].                    |

The descriptive actions such as **Component**, **Form*, and **UserControl** are only recognized by Visual Studio, and may be considered optional as Visual Studio will automatically deduce the types when it first examines the project. You only need to specify these actions to avoid unnecessary modifications to the project files on save.

### Applies To ###

Individual file configurations.

### Availability ###

**Compile**, **Copy**, **Embed**, and **None** are available in Premake 4.x. All actions are available in Premake 5.0 or later.

## Examples ##

Embed all PNG images files into the target binary.
 
```
#!lua
configuration '**.png'
   buildaction "Embed"
```

[1]: http://msdn.microsoft.com/en-us/library/ms228287(v=vs.90).aspx
[2]: http://msdn.microsoft.com/en-us/library/a6h7e207(v=vs.71).aspx