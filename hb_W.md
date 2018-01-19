[[Home]]    

* **hb_WAEval( `<pBlock>` ) *➜* NIL**     
evaluates given `<pBlock>` in each used worakrea.

* **hb_Week( `<dDate>, [@<nYear>], [@<nDayOfWeek>]` ) -> nWeek**    
Returns the week number of year for the given `<dDate>` (the returned value is [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) compliant).   
Can also grab the year and week day number into `<nYear>` and/or `<nDayOfWeek>` optional parameters if they are passed by reference.    
*:new: <u>Note:</u> this is a new function available after [2017-02-08 19:36 UTC+0100 commit by Przemyslaw Czerpak](https://github.com/harbour/core/commit/459cd1a2c5a0820e094b3d1fd773405801d46f25)*

* **hb_WildMatch( `<cPattern>, <cValue> [, <lExact>]` ) *➜* lMatch**     
compares `<cValue>` with `<cPattern>` which may contain wildcard characters (`?*`).    
When optional parameter `<lExact>` is TRUE, then it will check if whole `<cValue>` is covered by `<cPattern>` else it will check if `<cPattern>` is a prefix of `<cValue>`. If the `cPattern` is an empty string, function returns `.T.`

* **hb_WildMatchI(`<cPattern>, <cValue>`) *➜* lMatch**       
similar to above *'hb_WildMatch()'* but case insensitive.

 ***
 NOTE: For hb_wapi\* and hb_win* family functions see [[APIs]] - [[HBWIN]]

[[Home]]    
