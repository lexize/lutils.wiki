### LUtils
Main class of LUtils. Can be accessed with global variable `lutils`.

---
* `file` ([Reference](https://github.com/lexize/lutils/wiki/LUtilsFile-reference))\
   LUtils submodule used for work with files and folders inside your avatar data folder. Always **NIL** if script runner isn't host.
* `regex` ([Reference](https://github.com/lexize/lutils/wiki/LUtilsRegex-reference))\
   LUtils submodule used for work with Regex in Figura scripts.
* `json` ([Reference](https://github.com/lexize/lutils/wiki/LUtilsJson-reference))\
   LUtils submodule used for work with JSON in Figura scripts.
* `misc` ([Reference](https://github.com/lexize/lutils/wiki/Placeholder))\
   LUtils submodule that contains features that can't be contained by any category.

---
How to use:
```lua
local file = lutils.file; -- Accessing "file" submodule
local json = lutils.json; -- Accessing "json" submodule
local regex = lutils.regex; -- Accessing "regex" submodule
local misc = lutils.misc; -- Accessing "misc" submodule
```