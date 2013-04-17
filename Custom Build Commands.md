**Custom build commands are a new feature coming in Premake 5.0.** This is a new feature, and still incomplete. Give it a try, and post your feedback to [the Premake forums](http://industriousone.com/forums/premake).

Custom build commands provide the ability to compile or process new types of files, other than the C/C++ or C# files Premake supports out of the box. You can compile a Cg shader program, or process an image.

## Example Usage ##

Here is an example configuration to compile all Lua files in a project to C:
 
```
#!lua
configuration '**.lua'
   -- A message to display while this build step is running (optional)
   buildmessage 'Compiling %{file.relpath}'

   -- One or more commands to run (required)
   buildcommands {
      'luac -o "%{cfg.objdir}/%{file.basename}.out" "%{file.relpath}"'
   }

   -- One or more outputs resulting from the build (required)
   buildoutputs { '%{cfg.objdir}/%{file.basename}.c' }

```

The basic syntax follows Visual Studio's model, but it should be easy to see how it would translate to makefiles.

Build rules follow the same configuration scoping as the rest of the Premake API. You can apply rules to a specific platform or build configuration, to specific files or all files, or to any combination.

If the outputs include any object files, they will be automatically added to the link step. Ideally, any source code files included in the outputs would be fed back into the build, but that is not the case currently.


## Current Issues ##

Custom build commands currently have a few shortcomings. Help fixing these issues, or any other gaps, would be most appreciated!

* There is limited detection of paths in the build commands. Tokens that
  expand to absolute paths (most of them do, i.e. %{cfg.objdir}) are properly
  made project relative. Custom tokens, or paths hardcoded inline with the
  commands, must be specified relative to the generated project location.

* Commands that output C/C++ source files are not fed into the build 
  process yet (but commands that output object files are fed to the 
  linker).

* The generated makefile rule only takes the first output into account
  for dependency checking.

(Did I miss anything?)