:back: [[Home]]    

* **hb_gcAll() *➜* NIL**        
Scans the memory and releases all garbage memory blocks.

* **hb_gcStep()**   

* **hb_Get() *➜* oGet**        
Creates a new Get object. For more, inspect [**tget.prg**](https://raw.githubusercontent.com/harbour/core/master/src/rtl/tget.prg) and [**tgethb.prg**](https://raw.githubusercontent.com/harbour/core/master/src/rtl/tgethb.prg) Harbour source files.\
Below is a sample code utilizing `hb_Get()` to create a password-like Get object:
   ```Harbour
   PROCEDURE Main()
   LOCAL cValidPass := "Top Secret"
   LOCAL cPass := GetPassword()
   LOCAL GetList
   
   CLS
   IF ! (cPass == cValidPass)
      ? "Access not allowed!"
   ELSE
      ? "Access granted!"
   ENDIF
   ? "---"
   ? "password expected: " + cValidPass
   ? "password entered : " + cPass


   FUNCTION GetPassword( cPrompt, nRow , nCol )
   LOCAL GetList := {}
   LOCAL cPass   := Space(30)
   LOCAL oGet

   hb_Default( @cPrompt, "Enter password:" )
   hb_Default( @nRow, 0 )
   hb_Default( @nCol, 0 )

   oGet := hb_Get():New( nRow, nCol+Len( cPrompt )+2 , ;
                         {|x| IIf( x == NIL, cPass, cPass := x )}, "cPass" )
   oGet:PostBlock := {|| ! Empty(cPass)} // valid block: Empty pass not allowed!
   oGet:Picture := "@S10"  //  // the get picture: modify as needed.
   oGet:ColorSpec := "w/b,r/w" // color
   oGet:HideInput := .T. // this one does the real trick!
   oGet:Style := Chr(7)

   AAdd(GetList, oGet)

   SAVE SCREEN
   CLS
   @ nRow, nCol SAY cPrompt
   ReadModal(GetList)
   RESTORE SCREEN

   RETURN RTrim( cPass )
   ```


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

**NOTE:** there is a group of **HB_GZ\*\*\*()** core function which, alphabetically, should probably be placed here. However, I thought to move them at [**Compress**](https://github.com/Petewg/harbour-core/wiki/Compress#harbour-core-compress-zlib-etc-functions) dedicated page, for to be along with the other (contrib) compression functions. 
(Also there, have been included the relevant **HB_ZLib\*\*\*()** core functions).

:back: [[Home]]   

