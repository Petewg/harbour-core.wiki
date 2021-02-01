Back to [[Home]]    
* **ordCondSet( `[<cForCondition>], [<bForCondition>], [<lAllRecords>], [<bWhileCondition>], [<bEval>], [<nInterval>], [<nStart>], [<nNext>], [<nRecord>], [<lRest>], [<lDescend>], [<reserved>], [<lAdditive>], [<lCurrent>], [<lCustom>], [<lNoOptimize>], [<cWhileCondition>], [<lTemporary>], [<lUseFilter>], [<lExclusive>]`) *➜* lSucces**     
set the condition and scope for an order and returns true on success, false on error. 

* **ordCount(`[<cOrderBagName>]`) *➜* nOpenIndexes**   
Returns the number of indexes that are open in a work area.   
*NOTE: This function is a new Harbour function implemented in the original CA-Cl\*pper namespace. This should have been marked as HB_EXTENSION, but it's not.*

* **ordCreate(`<cOrderBagName>,[<cOrderName>],<cKeyExpr>,[<bKeyExpr>],[<lUnique>]`) *➜* NIL**     
creates an order in an order-bag for the database open in the current work area.   
`<cOrderBagName>` is the name of the index file on disk, containing one or more orders. If no extension specified then is used the default extension of the used RDD (f.e.: `.ntx` for DBFNTX RDD)    
`<cOrderName>` is the name of the order; optional if `<cOrderBagName>` has specified.   
`<cKeyExpr>` is an expression that returns the key value which identifies the order and can represent *character, date, logical*, or *numeric* data types.    
`<bKeyExpr>` optional code block that evaluates to a key value that is placed in the order; it is macro-compiled from *cKeyExpr*, if omitted.    
`<lUnique>` is an optional logical value that specifies whether a unique order is to be created. If omitted, defaults to the current global _SET_UNIQUE.   
**NOTE:** this function accepts an other four (undocumented) arguments! To the best of my knowledge, they're used for [`Relational integrity constraint`](http://www.computerbusinessresearch.com/Home/database/relational-integrity-constraint), perhaps intended to RDDs (?) that support  such functionality; I've put it here, just as a reference: cConstrName --\> Name of relational integrity constraint, cTargetName --\> Name of target relation table, aRelationKey --\> Array of columns in source table to match target primary key, lEnabled --\> Is constraint enabled? That's all I was able to decipher after reading the sources!   

* **ordDescend(`[<cOrder>|<nPosition>],[<cIndexFile>],[<lNewDescend>]`) ➜ lCurrentDescend**   
this function enables (when `lNewDescend==.T.`) or disables (`lNewDescend==.F.`) the descending seeking in an order/index *during runtime*; 
does not affect the *actual* descending *flag* created by the indexing processes which flag is 'physically' stored into the index file.   
If an invalid value for `<cOrder>|<nPosition>` is specified or the `<cIndexFile>` (if passed) is not open, a run-time error occurs. All arguments are optional.   
the function always returns the current state, i.e. the state before any change.


* **ordIsUnique(`[<cOrder> | <nPosition>], [<cIndexFile>]`) *➜* lUnique**   
The function returns the status of the indicated order's unique flag as a logical value.   
`<cOrder> | <nPosition>` is either the name of the order or its position in the order list. If omitted or NIL, the controlling
order is assumed. Specifying an invalid order will raise a runtime error.
`<cIndexFile>` is the name of an index file, including an optional
drive and directory (no extension should be specified). If `<cIndexFile>` is not open by the current process, a runtime error is raised. Use this argument with `<cOrder>` to remove ambiguity when there are two or more orders with the same name in different index files.


* **ordKey( `<cOrderName>|<nOrder> [, <cOrderBagName>]` ) *➜* cIndexKey**     
returns the key expression of an order.      
`<cOrderName>` is the name of the order or alternatively `<nOrder>` is the position in the order list.      
`<cOrderBagName>` is the name of index file in the disk that contains one or more orders. Is required only when multiple index files are opened and contain indexes with the same `<cOrderName>`.      

* **ordKeyAdd(`[<cOrder>|<nPosition>],[<cIndexFile>],[<expKeyValue>]`) *➜* lOk**     
adds keys to a custom built order which is an order that is
     not automatically maintained by the DBFCDX driver.  You can determine if
     an order is custom built using DBORDERINFO(DBOI_CUSTOM, ...).  When you
     create such an order, it is initially empty.  You must then manually add
     and delete keys using ORDKEYADD() and ORDKEYDEL().

* **ordKeyCount(`[cOrderName] [, cOrderBagName]`) *➜* TotalKeys**     
returns total number of order keys.

* **ordKeyDel(`[<cOrder>|<nPosition>],[<cIndexFile>],[<expKeyValue>]`) *➜* lOk**     
deletes a key from a custom built order which is an order
     that is not automatically maintained by the DBFCDX driver.

* **ordKeyGoto(`<nOrderKeyPos>`) *➜* lOk**       
moves order key-pointer to a new order position.

* **ordKeyNo(`[cOrderName] [, cOrderBagName]`) *➜* nOrderKeyPos**     
returns the current key number (positional).      

* **ordKeyRelPos( [nNewPos] ) *➜* nOldPos**      
returns relative position in index file (in the range from `> 0.0` to `< 1.0`). Returned value is same as the result of division `ordKeyNo() / ordKeyCount()`  but much faster.

* **ordKeyVal() *➜* uKeyValue|NIL**   
returns the current record's _**key value**_.   
The _data type_ of the value is the same as that of the key expression used to
create the order. However, the function returns **NIL** when:   
   - There is no controlling order   
   - The record pointer is at the end of file (in which case, the `Eof()` function returns true `.T.`)   
   - There is no key defined for this record (for example, the record pointer has been moved to a record that does not meet the order's **`'for'`** condition or that lies outside of its specified scope)   

  The value returned by `ordKeyVal()` is retrieved from the controlling order, action which is **faster** than accessing the actual record into database file.   
*NOTE: This function is a new Harbour function (does not exist in the original CA-Cl\*pper).*

* **ordListAdd(`<cOrderBagName>,[<cOrderName>]`) *➜* NIL**       
opens an index file in a used work area and adds all contained indexes to the list of open indexes. Does not affect the controlling index, unless it is the first opening index file in the work area.

* **ordListClear() *➜* NIL**      
closes all indexes opened in a work area.

* **ordListRebuild() *➜* NIL**      
This function rebuilds (recreates) **all** the orders (indexes) in the current or aliased order list.
It is equivalent to _REINDEX_ command. To rebuild a single order, _ordCreate()_ should be used.

* **ordName( `[<nOrder>] [,<cIndexFile>]` ) *➜* cIndexName**       
returns the name of the specified order in the current order list or the specified order bag if opened in the current order list.

* **ordNumber( `[<cOrderName>] [, <cOrderBagName>]` ) *➜* nOrder**      
returns an integer that represents the position of the specified order in the order list.

* **ordSetFocus(`[<cOrderName>|<nOrder>] [,<cOrderBagName>]`)*➜* cPrevOrderNameInFocus**      
selects an index opened in a work area as the `controlling` index. 

* **ordSetRelation(`<nArea>|<cAlias>, <bKey>, [<cKey>]`) *➜* NIL**       
creates a relation between the current work area (parent) and a secondary work area (Child) specified with `<nArea>` or `<cAlias>`. 

* **ordSkipRaw() *➜* ???**       
(TODO!)

* **ordSkipUnique(`[<nDirection>]`)** *➜* lSuccess**       
Move the record pointer to the next or previous **unique key** in the controlling order.   
`<nDirection>` specifies whether the function will skip to the next or previous key. If omitted or specified as `1` causes the record pointer to skip forward to the next unique key. A negative value forces a backward move towards previous unique key.   
Returns `.T.` (true) on success or `.F.` (false) otherwise.   
This function allows to make a non-unique order look like a unique order. Each time it's used, record pointer is moving to the next (or previous) unique key exactly as if was skipping through a unique order. This function eliminates the problems associated with maintaining a unique order, while provides fast access to unique keys.

* **ordWildSeek( `<cWildCardString>, [<lCurrentRec>], [<lBackwards>]` ) *➜* lFound**       
Searches the controlling index for a given string pattern and returns `.T.` if a record matching the ` <cWildCardString>` was found or `.F.` if nothing found.   
As implied by its name, the searched `<cWildCardString>` can contain wildcard characters (such as the question mark `?`, that matches exactly one character in the position it is placed and the asterisk character `*`, that matches zero or more characters from the position it is put and forward). Worth to noted that in case of no matching key found, the record pointer is **always** moved to the `ghost record` (i.e., beyond end of file) ignoring the `SOFTSEEK` setting. We'd say that ordWildSeek() performs a "HARDSEEK", unlike the regular dbSeek() function which honors the global `SOFTSEEK` setting and also offers a separate parameter to suitably adapt the pointer positioning.   
Optional parameter `<lCurrentRec>` specifies whether the search shall start from the current record (when `.T.`) or from the first (or last, see below `<lBackwards>`) record. Default is `.F.`, i.e. start from top (or bottom).   
`<lBackwards>` flag determines the direction the lookup is performed. If it's `.F.` (which is the default value) the search goes forwards up to the end of file, if it's `.T.`, the search is backward, i.e., towards the beginning of file.   
*NOTE: This function is a Harbour extension (does not exist in the original CA-Cl\*pper).*

#
* **OS() *➜* cOSName**       
returns the operating system name as a character string.

* **OutErr( `<exp list>` ) *➜* NIL**        
writes a list of values to the standard error device

* **OutStd( `<exp list>` ) *➜* NIL**      
writes a list of values to the standard output device 

Back to [[Home]]    