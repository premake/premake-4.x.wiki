[Home](Home) > [Scripting With Premake](Scripting With Premake) > Build Settings

---

# Build Settings #

Premake provides an ever-growing list of build settings that you can tweak; the following table lists some of the most common configuration tasks with a link to the corresponding function. As you can see, the [flags](flags) function provides most of the features, and is a good place to start if you aren't sure how to make something go.

|   |   |
|---|---|
| **Specify source code files** | [files](files), [excludes](excludes) |
| **Define compiler or preprocessor symbols** | [defines](defines) |
| **Locate include files** | [includedirs](includedirs) |
| **Link against libraries, frameworks, or sibling projects** | [links](links), [libdirs](libdirs) |
| **Enable debugging information** | [flags](flags) |
| **Optimize for size or speed** | [flags](flags) |
| **Turn compiler or linker features on or off** | [flags](flags), [buildoptions](buildoptions), [linkoptions](linkoptions) |
| **Set the name or location of the compiled target file** | [targetname](targetname), [targetextension](targetextension), [targetprefix](targetprefix), [targetdir](targetdir) |

For a comprehensive list of available settings and functions, see the [Scripting Reference](Scripting_Reference) page.

If you think something should be possible and you can't figure out how to do it, feel free to [post a question in the forums](https://groups.google.com/forum/#!forum/premake-development) and someone will help you out.