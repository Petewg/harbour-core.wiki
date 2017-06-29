:back: **[[Home]]**   
* **hb_ACmdLine() *➜* aArray**          
It returns array with all command line parameters. Unlike 'hb_AParams(__dbgProcLevel() - 1)', 
hb_ACmdLine() returns all parameters also hidden ones, just like 'hb_CmdLine()' function and 'hb_argv()/hb_argc()'.

* **hb_ADel(`<aArray> [, <nPos>, <lAutoSize>]`) *➜* aArray**     
Deletes the value at position `<nPos>` of array `<aArray>` moving all the following values to the previous position.    If `<lAutoSize>` is .T., then the last element is deleted and the size of the array is decreased by one, otherwise `NIL` will be stored in the last element of the array, as in 'ADel()'. Default values: `<nPos>` = 1, `<lAutoSize>` = .F. 

* **hb_Adler32(`<cValue> [, <nStart>]`) *➜* nChkSum**    
calculates and returns the checksum of `<cValue>` using `Adler32` algorithm.

* **hb_AIns(`<aArray> [, <nPos>, <uValue>, <lAutoSize>]` ) *➜* aArray**    
Inserts `<uValue>` in the `<nPos>` position of the array, moving all the items to the next position. If `<lAutoSize>` is .T., a new element will be added, making room for the previous last element, else the size of `<aArray>` won't change and the last item of `<aArray>` will be lost. Default values: `<nPos>` = 1, `<lAutoSize>` = .F. 

* **hb_Alert(`xMessage, aOptions, [cColorNorm] [, nDelay]`) *➜* nSelection**   
returns `nOption` selected, or `0` if `Esc` pressed, or `1` if nDelay seconds has passed without user action. Supports all variables types (not just strings) when an array is passed as first parameter. `cColorNorm` is a color pair for painting box, message and options, `nDelay` is number of seconds to wait for user response before abort (default value is `0=wait forever`). *Note:* if the user attempts to move between options using right or left arrow key, the delay is set to `0`.

* **hb_ANSIToOEM() *➜* (depreciated!)**  
❌ use [hb_Translate()](./hb_T/#translate) instead.

* **hb_AParams(`[<nUpLevel>]`) *➜* aParamList**     
returns an array with the parameters passed to a function. `<nLevel>` lets you obtain the parameter list of the caller functions up in the call tree. *NOTE: returns current value of parameters which might have been changed by user code, so they potentially be different than original parameters passed to given function.*

* **hb_argc() *➜* nArgs**     
returns the number of command line arguments passed to the application, this also includes the internal arguments.

* **hb_argCheck(`<cArg>`) *➜* lSet**      
Check if an internal switch has been set.

* **hb_argShift(`[<lShift>]`) *➜* NIL**      
updates the parameters list (that are retrieved/utilized by 'hb_arg*()' family functions) by removing the 1-st one and replacing it by others. If `<lShift>` is `.T.` then first non internal parameter is moved to hb_argv(0) (i.e. hb_progname()) and all next are shifted.

* **hb_argString(`<cArg>`) *➜* cValue**      
returns the value of an internal switch.

* **hb_argv(`[<nArg>]`) *➜* cArg**     
returns a command line argument passed to the application. Calling it with the parameter `zero` or no parameter, it will return the name of the executable, as written in the command line.

* **hb_ArrayToParams(`<aValue>`) *➜* aValue[ 1 ] [, aValue>[ N ] ]**    
converts array into list of items which can be used as function parameters, array-values or array-indexes in the same way as `...` operator.

* **hb_AScan(`<aArray>, <uValue> [, <nStart>, <nCount>, <lExact> ]`) *➜* nPosition**     
Scans (left to right) for `<uValue>` into `<aArray>` and returns `nPosition` of found or `zero` if nothing found. If `<lExact>` is given, overrides the `_SET_EXACT` setting.

* **hb_ascii...() family functions**   
Bellow functions (except of `hb_asciiIsDigit`) work exclusively with **seven-bit** ASCII encoded strings (characters from capital `A` up to lower `z`), which means that aren't suitable for strings containing characters above ASCII code 127 (practically, only strings encoded in 437 codepage are usable, while extended ASCII **eight-bit** character sets are not supported!)
   * **hb_asciiIsAlpha( `<cString>` ) *➜* .T.|.F.**   
     returns .T. if the **1rst** character of `<cString>` is an alphabet character (in the range of `A`...`z`)
   * **hb_asciiIsDigit( `<cString>` ) *➜* .T.|.F.**   
     returns .T. if the **1rst** character of `<cString>` is a number (0...9)
   * **hb_asciiIsLower( `<cString>` ) *➜* .T.|.F.**   
     returns .T. if the **1rst** character of `<cString>` is lowercase
   * **hb_asciiIsUpper( `<cString>` ) *➜* .T.|.F.**   
     returns .T. if the **1rst** character of `<cString>` is uppercase
   * **hb_asciiLower( `<cString>` ) *➜* lower cased string**   
     converts `<cString>` to lowercase 
   * **hb_asciiUpper `<cString>` ) *➜* upper cased string**    
     converts `<cString>` to uppercase

* **hb_At(`<cSearchFor>, <cIntoString>, [<nStart>], [<nEnd>]`) *➜* nPosition**    
returns a positive numeric value (or zero if nothing found) which is the position in `<cIntoString>` where `<cSearchFor>` is found. Search is **case sensitive** and  starts from `<nStart>` (default=1) up to `<nEnd>` (default=Len(cIntoString)).

* **hb_AtI(`<cSearch>, <cString>, [<nStart>], [<nEnd>]`) *➜* nPos**     
Same as hb_At(), but **case-Insensitive**.   

* **<a name="atoken"></a>hb_ATokens(`<cString>, [<cDelimiter>|lEOL], [<lSkipStrings>], [<lDoubleQuoteOnly>]`) *➜* aTokens**      
returns an array filled with all individual tokens of a string, that is, all the separate sub-strings that are delimited by either `<cDelimiter>` or by `EOL` (end of line) if `<lEOL>` has been passed (instead of `<cDelimiter>`) and evaluates to `.T.`   
   - If neither `<cDelimiter>` nor `<lEOL>` specified then as delimiter is used an empty space (default).   
   - If `<lSkipStrings>` is .T. (default=.F.), the quoted sub-strings (if any, inside cString) are not tokenized (i.e. are not searched for `<cDelimiter>`).   
   - If `<lDoubleQuoteOnly>` is .T. only the double quote `"` is considered as a quote sign. This argument is meaningful only when `<lSkipStrings>=.T.`      

   - NOTES:  
     - 1) tokenization is case sensitive, in the (rare) case that `<cDelimiter>` is a letter-character.  
     - 2) The delimiters are removed from tokens.   

   - See also: [more tokenization functions](./hb_T/)

:back: [[Home]]