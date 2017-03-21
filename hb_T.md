[**:back:  Home**](./Home)   


* **hb_TokenCount( `<cString> [, <cDelimiter>, <lSkipStrings>, <lDoubleQuoteOnly> ]` ) *➜* nTokens**       
returns the number of tokens (i.e. individual words between delimeters or spaces if no delimiters given) in the string.   
NOTE: If `<cDelimiter>` specified and `<cDelimiter>` not found in `<cString>` this function returns `1`.   
See also: [**hb_Atokens()**](./hb_A/#atoken) for more detailed info about parameters and default values.

* **hb_TokenGet( `<cString>, <nToken> [, <cDelimiter>, <lSkipStrings>, <lDoubleQuoteOnly>]` ) *➜* cToken**         
returns the `<nToken>`'th token in the string.   
If there is no `<nToken>` it returns null string. It will also return a null string if `<nToken>` == `NIL` or `0`.   
See also: [**hb_Atokens()**](./hb_A/#atoken) for more detailed info about parameters and default values.

* **hb_TokenPtr( `<cString>, [@]<nPos> [, <cDelim>, <lSkipStrings>, <lDoubleQuoteOnly>]` ) *➜* cToken**        
returns the first token found in a string. First, it will search for a token separator starting from `<nPos>` character and will return the following token (or portion of it). It is `0-based`, which means you have to pass `<nPos>=0` to get the 1st token. If `<nPos>` is passed by `@reference`, it will hold the position from where the next token search will start.

* **<a name="translate"></a>hb_Translate( `<cString>, <cCodePageID_From>, <cCodePageID_To>` ) *➜* cConvertedString**        
converts a string from one code page to the other. Before invoking the function, you must have REQUESTed both code page modules needed for conversion.
   For a complete list of code-pages supported by Harbour 
       see [hb_cdpList() function](https://github.com/Petewg/V-harbour-core/wiki/hb_C#hb_cdpList)   
    - example:   
   ```Harbour   
      REQUEST hb_codepage_elwin, hb_codepage_el737  
      hb_Translate( "τα πάντα ρεί", "ELWIN", "EL737" ) 
     // converts from codepage `win 1253` to `OEM 737
   ````

* **hb_TSToStr( `<tTimeStamp> [, <lPacked>]` ) *➜* cTimeStamp**          
returns `<cTimeStamp>` with the format `YYYY-MM-DD hh:mm:ss.fff`. If `<lPacked>` is .T. empty elements of the timestamp will be stripped out. 

* **hb_TSToUTC( `[<tLocalTime>]` ) *➜* tUtcTime**     
converts a local time `tTIMESTAMP` to `UTC` time.

* **hb_TtoC( `<dDate>|<tTimeStamp> [, <cDateFormat>, <cTimeFormat>]` ) *➜* cTimeStamp**     
converts date or timestamp values to timestamp formatted strings.

* **hb_TtoD( `<dDate>|<tTimeStamp> [, @<nSeconds>|@<cTime>, @<cTimeFormat>]` ) *➜* dDate**        
extracts date and time information from a `timestamp` or `date` value. It returns the date part as a date value. If `<@nSeconds>` or `@<cTime>` parameter is passed by reference then it obtains either the number of seconds in given day specified by `timestamp` value or the time as time string. If no `<cTimeFormat>` passed, then `_SET_TIMEFORMAT` is used.

* **hb_TtoN( `<dDate>|<tTimeStamp>` ) *➜* nValue**        
converts a date or timestamp value to numeric value. The integer part of returned `<nValue>` is the date part represented as a `Julian` date value, and the decimal part is the time part represented as milliseconds 
from midnight.   
<u>**NOTE:**</u> the returned `nValue` must not be confused with [Unix time number](https://en.wikipedia.org/wiki/Unix_time#Representing_the_number), since they're totally different!

* **hb_TtoS( `<dDate>|<tTimeStamp>` ) *➜* cDateTime**      
converts a date or timestamp value to string formated as `YYYYMMDDHHMMSSFFF`.   
* **hb_TToHour( `<tTimeStamp>` ) *➜* nHours**   
* **hb_TToMin ( `<tTimeStamp>` ) *➜* nMinutes**   
* **hb_TToSec ( `<tTimeStamp>` ) *➜* nSeconds**   
* **hb_TToMSec( `<tTimeStamp>` ) *➜* nMilliseconds**   
The above four functions convert the `<tTimeStamp>` timestamp value to *hours,
minutes, seconds* and *milliseconds* respectively.   
The value returned is a **floating** point number with fractional part representing the
rest (decimal remainder) of conversion, except of `hb_TToMSec()` function which returns milliseconds as an **integer** value.   
*NOTE:* **new functions,** available after [2016-12-15 12:51 UTC+0100 commit](https://github.com/harbour/core/commit/a52a2e57a46325c3eddec0dc3e83f6262e89ba66) (they are not available in earlier versions).   

[**:back:  Home**](./Home)   