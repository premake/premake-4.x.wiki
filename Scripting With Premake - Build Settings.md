[Home](Home) > [Scripting With Premake](Scripting With Premake) > Build Settings

---

# Build Settings #

Premake provides an ever-growing list of build settings that you can tweak; the following table lists some of the most common configuration tasks with a link to the corresponding function. As you can see, the [flags](Scripting_Reference_-_flags) function provides most of the features, and is a good place to start if you aren't sure how to make something go.

|   |   |
|---|---|
| **Specify source code files** | [files](Scripting_Reference_-_files), [excludes](Scripting_Reference_-_excludes) |
| **Define compiler or preprocessor symbols** | [defines](Scripting_Reference_-_defines) |
| **Locate include files** | [includedirs](Scripting_Reference_-_includedirs) |
| **Link against libraries, frameworks, or sibling projects** | [links](Scripting_Reference_-_links), [libdirs](Scripting_Reference_-_libdirs) |
| **Enable debugging information** | [flags](Scripting_Reference_-_flags) |
| **Optimize for size or speed** | [flags](Scripting_Reference_-_flags) |
| **Turn compiler or linker features on or off** | [flags](Scripting_Reference_-_flags), [buildoptions](Scripting_Reference_-_buildoptions), [linkoptions](Scripting_Reference_-_linkoptions) |
| **Set the name or location of the compiled target file** | [targetname](Scripting_Reference_-_targetname), [targetextension](Scripting_Reference_-_targetextension), [targetprefix](Scripting_Reference_-_targetprefix), [targetdir](Scripting_Reference_-_targetdir) |

For a comprehensive list of available settings and functions, see the [Scripting Reference](Scripting_Reference) page.

If you think something should be possible and you can't figure out how to do it, feel free to [post a question in the forums](http://industriousone.com/forums/premake) and someone will help you out.