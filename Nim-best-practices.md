* no `quit`, use assert or doAssert
* instead of `str &= &"=\"{val}\""` use `str &= &"={val.quoteShell}"`` (ie, quoteShell is more robust and doesn't add quote when un-needed)
* use procs (possibly that run at CT) instead of macros whenever possible (as rule of thumb, whenever inputs are not `untyped`)
* no global variables (or if really needed, only 1 that encapsulates all)
* generated outputs all go somewhere under a single gitignored dir

