[[Home]]    

* **hb_WAEval( `<pBlock>` ) -> NIL**     
evaluates given `<pBlock>` in each used worakrea.

* **hb_WildMatch( `<cPattern>, <cValue> [, <lExact>]` ) -> lMatch**     
compares `<cValue>` with `<cPattern>` which may contain wildcard characters (`?*`).    
When optional parameter `<lExact>` is TRUE, then it will check if whole `<cValue>` is covered by `<cPattern>` else it will check if `<cPattern>` is a prefix of `<cValue>`. If the `cPattern` is an empty string, function returns `.T.`

* **hb_WildMatchI(`<cPattern>, <cValue>`) -> lMatch**       
similar to above *'hb_WildMatch()'* but case insensitive.

 ***
 NOTE: For hb_wapi\* and hb_win* family functions see [[Contribs]] - [[HBWIN]]

[[Home]]    
