### <a id="debug-current-inline-script"></a> ⚡️ debug-current-inline-script

This scriptlet is basically the same as [abort-current-inline-script](#abort-current-inline-script), but instead of aborting it starts the debugger.
**It is not supposed to be used in production filter lists!**

**Syntax**
```
! Aborts script when it tries to access `window.alert`
example.org#%#//scriptlet("debug-current-inline-script", "alert")
```
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/debug-current-inline-script.js)
* * *