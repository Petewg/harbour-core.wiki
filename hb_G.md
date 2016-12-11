[[Home]]    

* **hb_gcAll() -> NIL**        
Scans the memory and releases all garbage memory blocks.

* **hb_GetEnv(`<cEnvVar>, [<cDefaultValue>]`) -> cValue**        
retruns the value of the `<cEnvVar>` environment variable or `<cDefaultValue>` or an empty string if `<cEnvVar>` does not exist and no `<cDefaultValue>` specified.

* **hb_GetPID(`<cExeFile>`) -> nID** 
returns integer which is the Process ID of running `<cExeFile>`.

* **hb_GetProcess(`<cExeFile>, [@nProcessID]`) -> lSuccess**         
checks if a process `<cExeFile>` exists (i.e. if cExeFile is running) and optionally stores process ID to `@nProcessID` if passed by reference.

* **hb_GtInfo(`<nInfo>, [<xParam1>], [<xParam2>]`) -> xResult**        
returns and/or change many of GT driver settings. This is a sophisticated function with a plethora of accepted values / performed actions. For a quite long list of GTI_* actions, refer to `/harbour/include/gtinfo.ch` header file.       
*In any case, [take a look at this excellent page](https://github.com/zgamero/sandbox/wiki/HB_GT_INFO "GTI_INFO documentation by Juan Luis Gamero")* to get detailed documentation. Just note that not all settings are supported by all GT drivers.

* **hb_gtLock() -> lResult**     
it locks console to permit output only from current process (thread), which means that console output from any other thread is blocked.

* **hb_gtUnlock() -> lResult**      
unlocks previously locked console output.

* **hb_GtVersion() -> cGtID**       
returns GT identifier, e.g.: `WVT`

[[Home]]    