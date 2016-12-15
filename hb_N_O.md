[[Home]]    

* **hb_ntoc( `<nValue>, [nDecs]` ) -> cValue**     
it converts numeric value to string trying to keep all (or at least `nDecs`) significant digits in double numbers.      
Returns converted value or `null` string, if the nValue passed is not numeric (or not passed).       
*NOTE:* **new function**, available after [2016-06-20 commit, revision: 19525](https://github.com/harbour/core/commit/6df7fc613290427f49d24f08fef6836d374e9eb4) (it is not available in earlier versions).      
      
* **hb_NToHour( `<nTimeDiff>` ) -> nHours**   
* **hb_NToMin ( `<nTimeDiff>` ) -> nMinutes**   
* **hb_NToSec ( `<nTimeDiff>` ) -> nSeconds**   
* **hb_NToMSec( `<nTimeDiff>` ) -> nMilliseconds**   
The above four functions convert the `<nTimeDiff>` time difference to hours, minutes, seconds and milliseconds respectively.   
The returned value is a **floating point** number with fractional part representing the rest (decimal remainder) of conversion, except of `hb_NToMSec()` function which returns milliseconds as an **integer** value.   
*NOTE:* **new functions,** available after [2016-12-15 commit, revision: 19549](https://github.com/harbour/core/commit/a52a2e57a46325c3eddec0dc3e83f6262e89ba66) (they are not available in earlier versions).   
* **hb_ntos(` <nValue> `) -> cSstring**      
converts any numeric value to a string, trimming all the surplus spaces, equivalent to 'LTrim(Str( nNumber ))'.   
Returns converted value or `null` string, if the nValue passed is not numeric (or not passed).     

* **hb_NtoT(` <nValue> `) -> tTimeStamp**      
converts a numeric value `nValue` (which is evaluated as if being a [Unix time](https://en.wikipedia.org/wiki/Unix_time) value) to a timestamp.

* **hb_NumToHex(` <nDecNumber> [, <nHexDigits> ] `) -> cHexNumber**      
converts a decimal number into a hexadecimal number. You can specify the length of the resulting hexadecimal number with `<nHexDigits>`.


-------
* **hb_osPathDelimiters() -> cPathDelimiters**       
returns `\/:` on windows, `/` on *nixes.

* **hb_OsPathListSeparator() -> PathListSeparator**      
returns the character used as separator in a list of paths. It is semicolon `;` on windows, colon `:` on \*nixes.

* **hb_OsPathSeparator() -> OSpathSepator**     
returns the character used as path separator; usually backslash `\` on Windows, slash `/` on  \*nixes. Deprecated! Use `hb_ps()` instead.

[[Home]]    