[[Home]]    

* **hb_WAEval( `<pBlock>` ) *➜* NIL**     
evaluates given `<pBlock>` in each used worakrea.

* **hb_Week( `<dDate>, [@<nYear>], [@<nDayOfWeek>]` ) -> nWeek**    
Returns the week number of year for the given `<dDate>` (the returned value is [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) compliant).   
Can also obtain the year and/or week day number into `<nYear>` and `<nDayOfWeek>` optional parameters, if they are passed by reference.    
**WARNING!** 1st day of the week according to ISO 8601 is _Monday_ (and not _Sunday_, as it's widely regarded to be). This may lead to inaccurate/confusing results when the number returned into `<nDayOfWeek>` is being used as an argument on calling non-ISO 8601-conforming date functions like, for example, **hb_CDay()**. In such cases, either use _Dow()_ to determine the day number of week or alternatively _increment by `1`_ the `<nDayOfWeek>` value (or pre-increment it with `++` operator).\
*:new: <u>Note:</u> this is a new function available after [2017-02-08 19:36 UTC+0100 commit by Przemyslaw Czerpak](https://github.com/harbour/core/commit/459cd1a2c5a0820e094b3d1fd773405801d46f25)*

* **hb_WildMatch( `<cPattern>, <cValue> [, <lExact>]` ) *➜* lMatch**     
compares `<cValue>` with `<cPattern>` which may contain wildcard characters (`?*`).    
When optional parameter `<lExact>` is TRUE, then it will check if whole `<cValue>` is covered by `<cPattern>` else it will check if `<cPattern>` is a prefix of `<cValue>`. If the `cPattern` is an empty string, function returns `.T.`

* **hb_WildMatchI(`<cPattern>, <cValue>`) *➜* lMatch**       
similar to above *'hb_WildMatch()'* but case insensitive.

 ***
 NOTE: For hb_wapi\* and hb_win* family functions see [[APIs]] - [[HBWIN]]

[[Home]]    
