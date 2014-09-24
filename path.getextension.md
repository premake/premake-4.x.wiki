[Home](Home) > [Scripting Reference](Scripting Reference) > path.getextension

---

# path.getextension #

The **path.getextension** function returns the file extension portion of a path.

```
#!lua
p = path.getextension("path")
```

## Parameters ##

*path* is the file system path to be split.

## Return Value ##

The file extension portion of the path, or an empty string if no extension is present.