:back: [[Home]]    

* **hb_gcAll() *➜* NIL**        
Scans the memory and releases all garbage memory blocks.

* **hb_gcStep()**   

* **hb_Get()**   

* **hb_GetReadVar()**   

* **hb_GetStdErr()**   

* **hb_GetStdIn()**   

* **hb_GetStdOut()**   
   
* **hb_GetEnv(`<cEnvVar>, [<cDefaultValue>]`) *➜* cValue**        
retruns the value of the `<cEnvVar>` environment variable or `<cDefaultValue>` or an empty string if `<cEnvVar>` does not exist and no `<cDefaultValue>` specified.   

* **hb_gtAlert()**   

* **hb_gtCreate()**   

* **hb_GtInfo(`<nInfo>, [<xParam1>], [<xParam2>]`) *➜* xResult**        
returns and/or change many of GT driver settings. This is a sophisticated function with a plethora of accepted values / performed actions. 
   - For a quite long list of **GTI_\*** actions, refer to [/harbour/include/hbgtinfo.ch](https://github.com/harbour/core/blob/master/include/hbgtinfo.ch) header file.       
   - For detailed documentation about this function,  [see this excellent page](https://github.com/zgamero/sandbox/wiki/HB_GT_INFO).   
Just note that *not all* settings are supported by *all GT* drivers.

* **hb_gtLock() *➜* lResult**     
it locks console to permit output only from current process (thread), which means that console output from any other thread is blocked.

* **hb_gtReload()**   

* **hb_gtSelect()**   

* **hb_GTSYS()**   

* **hb_gtUnlock() *➜* lResult**      
unlocks previously locked console output.

* **hb_GtVersion() *➜* cGtID**       
returns GT identifier, e.g.: `WVT`

:back: [[Home]]   

