[ :back: Home](./Home)   


* **hb_langErrMsg(` <nErrorCode> `) *➜* cErrorMessage**      
return the error message associated with an error code using the current language selected. `<nErrorCode>` is one of the generic error codes (EG_...) defined in error.ch

* **hb_langMessage(` <nMsg>[, <cLangID>] `) *➜* cMessage**     
returns the (international) text associated with the code `<nMsg>`. Parameter `<cLangID>` is an optional language module ID; if not specified the currently selected language module is used. It is similar to `NationMsg()` but gives access to the  whole list of language messages: Day and month names, generic error messages, internal errors, and others...

* **hb_langName(` [<cLangID>] `) *➜* cLangName**       
returns the name of the language module in use or specified.

* **hb_langNew(` <cNewLangId>, <cNewLangCpId>, <cLangId>, <cLangCpId> `) *➜* lOK** 
dynamically creates new lang module, translating an existing one then registers it. (for usage example, see Harbour's ChangeLog.txt).

* **hb_langSelect(` [<LangID>][, <cCodepage>] `) *➜* cOldLangID**      
sets `<cNewLang>` as default language module for national messages like date/month names, internal warnings and errors, etc. Before calling the function, the language module `<cNewLang>` must have been REQUESTed (e.g.: REQUEST HB_LANG_PT , for Portuguese), otherwise RTE occurs. `<cCodepage>`  is the optional code-page ID into which the language module strings will be automatically converted (encoded) by Harbour.   
Returns the ***previous*** language ID setting.    

   #### ***Language List currently supported by Harbour*** (in alphabetic order)

   Display name         |Lang ID  
   :--------------------|:-------:
   Basque               | eu      
   Belorussian          | be      
   Bulgarian            | bg      
   Catalan              | ca
   Chinese Traditional  | zh
   Chinese Simplified   | zh_sim
   Croatian             | hr
   Czech                | cs
   Dutch                | nl
   Esperanto            | eo
   Estonian             | ee
   French               | fr
   Galician             | gl
   German               | de
   German-Austria       | de_AT
   Greek                | el
   Hebrew               | he
   Hungarian            | hu
   Icelandic            | is
   Indonesian           | id
   Italian              | it
   Korean               | ko
   Latvian              | lv
   Lithuanian           | lt
   Polish               | pl
   Portuguese           | pt
   Portuguese (Brazil)  | pt_BR
   Romanian             | ro
   Russian              | ru
   Serbian (cyrillic)   | sr_cyr
   Serbian (latin)      | sr_lat
   Slovak               | sk
   Slovenian            | sl
   Spanish              | es
   Spanish (Latin America)| es_419
   Swedish               |sv
   Turkish               |tr
   Ukrainian             |uk
#
* **hb_LeftEq(` <cString>, <cSubString> `) *➜* lEqual**    
 returns .T. when all characters (with the given order) of `<cSubString>` matching to leftmost (same length) part of `<cString>`. Basically it's equivalent to: `( Left( <cString1>, Len( <cString2> ) ) == <cString2> )`, but faster and shorter. Can be used f.e. to check if `<cString>` *begins with* `<cSubString>`.  **NOTE: Case sensitive!**

* **hb_LeftEqI(` <cString>, <cSubString> `) *➜* lEqual**      
returns .T. when all characters (with the given order) of `<cSubString>` matching to leftmost (same length) part of `<cString>`. Same as 'hb_LeftEq()' but **case insensitive!**
#
(just started...)   
[s'n'r](https://groups.google.com/d/msg/harbour-users/RaZf0cXG_6k/dnE8eOMVBQAJ)
*    hb_libError()
*    hb_libExt()
*    hb_libFree()
*    hb_libGetFunSym()
*    hb_libLoad()
*    hb_libName()
*    hb_libPostfix()
*    hb_libPrefix()
*    hb_libSuffix()

#
[**:back:Home**](./Home)
