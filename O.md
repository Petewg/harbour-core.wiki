Back to [[Home]]    
* **ordCondSet( `[<cForCondition>], [<bForCondition>], [<lAllRecords>], [<bWhileCondition>], [<bEval>], [<nInterval>], [<nStart>], [<nNext>], [<nRecord>], [<lRest>], [<lDescend>], [<reserved>], [<lAdditive>], [<lCurrent>], [<lCustom>], [<lNoOptimize>], [<cWhileCondition>], [<lTemporary>], [<lUseFilter>], [<lExclusive>]`) *➜* lSucces**     
set the condition and scope for an order and returns true on success, false on error. 

* **ordCount(`[<cOrderBagName>]`) *➜* nOpenIndexes**   
Returns the number of indexes that are open in a work area.   
*NOTE: This function is a new Harbour function implemented in the
         original CA-Cl\*pper namespace. This should have been
         marked as HB_EXTENSION, but it's not.*

* **ordCreate(`<cIndexFile>,[<cIndexName>],<cIndexExpr>,<bIndexExpr>,[<lUnique>]`) *➜* NIL**     
creates an index for the database open in the current work area.

* **ordIsUnique(`[<cOrder> | <nPosition>], [<cIndexFile>]`) *➜* lUnique**   
     `<cOrder> | <nPosition>` is the name of the order or a number
     representing its position in the order list. If omitted or NIL, the controlling
     order is assumed. Specifying an invalid order will raise a runtime error.
     `<cIndexFile>` is the name of an index file, including an optional
     drive and directory (no extension should be specified). If `<cIndexFile>` is not open by the current process, a runtime error is raised. Use this argument with `<cOrder>` to remove ambiguity when there are two or more orders with the same name in different index files.
The function returns the status of the indicated order's unique flag as a logical value.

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

* **ordKeyDel(`[<cOrder>|<nPosition>],[<cIndexFile>],[<expKeyValue>]`) *➜* lOk**     
deletes a key from a custom built order which is an order
     that is not automatically maintained by the DBFCDX driver.

* **ordKeyCount(`[cOrderName] [, cOrderBagName]`) *➜* TotalKeys**     
returns total number of order keys.

* **ordKeyGoto(`<nOrderKeyPos>`) *➜* lOk**       
moves order key-pointer to a new order position.

* **ordKeyNo(`[cOrderName] [, cOrderBagName]`) *➜* nOrderKeyPos**     
returns the current key number (positional).      

* **ordKeyRelPos( [nNewPos] ) *➜* nOldPos**      
returns relative position in index file (in a range from 0.0 to 1.0).

* **ordListAdd(`<cOrderBagName>,[<cOrderName>]`) *➜* NIL**       
opens an index file in a used work area and adds all contained indexes to the list of open indexes. Does not affect the controlling index, unless it is the first opening index file in the work area.

* **ordListClear() *➜* NIL**      
closes all indexes opened in a work area.

* **ordName( `[<nOrder>] [,<cIndexFile>]` ) *➜* cIndexName**       
returns the name of the specified order in the current order list or the specified order bag if opened in the current order list.

* **ordNumber( `[<cOrderName>] [, <cOrderBagName>]` ) *➜* nOrder**      
returns an integer that represents the position of the specified order in the order list.

* **ordSetFocus(`[<cOrderName>|<nOrder>] [,<cOrderBagName>]`)*➜* cPrevOrderNameInFocus**      
selects an index opened in a work area as the `controlling` index. 

* **ordSetRelation(`<nArea>|<cAlias>, <bKey>, [<cKey>]`) *➜* NIL**       
creates a relation between the current work area (parent) and a secondary work area (Child) specified with `<nArea>` or `<cAlias>`. 

* **ordWildSeek( `<cWildCardString>, [<lCurrentRec>], [<lBackwards>]` ) *➜* lFound**       
returns .T. if a record matching `<cWildCardString>` found in the controlling index, or .F. otherwise.

* **OS() *➜* cOSName**       
returns the operating system name as a character string.

* **OutErr( `<exp list>` ) *➜* NIL**        
writes a list of values to the standard error device

* **OutStd( `<exp list>` ) *➜* NIL**      
writes a list of values to the standard output device 

Back to [[Home]]    