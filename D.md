Back to [[Home]]   
* **Date() *➜* dCurDate**        
returns the current system date as reported by the system clock.

* <a name="day"></a> **Day( `<dDate>` ) *➜* nDay**        
returns the numeric day of the month of `<dDate>`. When `<dDate>` is an empty date, the function returns zero. 

* **Days( `<nSecs>` ) *➜* nDay**        
converts `<nSecs>` seconds to the equivalent number of days

* **DaysInMonth( `<nMonth>`, `<lLeapYear>` ) *➜* nDaysInMonth**        
returns the number of days in month.

* **DaysToMonth( `<nMonth>, <lLeapYear>` ) *➜* nDaysToMonth**        
return total number of days from first of Jan to beginning of `<nMonth>`.

* **dbAppend( `[<lUnLockAll>]` ) *➜* <lSuccess>**        
adds a new empty record to the end of the database in the current or aliased work area. By default
`[<lUnLockAll>]` is .T. which means that all pending locks are released.

* **dbClearFilter() *➜* NIL**        
clears any active filter condition for the current or aliased work area.

* **dbClearIndex() *➜* NIL**        
closes all indexes open in the current work area.

* **dbClearRelation() *➜* NIL**        
clears all active relations in the current work area.

* **dbCloseAll() *➜* NIL**        
close all open databases, associated indexes and format files and moves the work area pointer to the first position.

* **dbCloseArea() *➜* NIL**        
closes an open database (if any) in the selected or aliased work area.

* **dbCommit() *➜* NIL**        
updates a database and all related index buffers for the current or aliased work area only.

* **dbCommitAll() *➜* NIL**        
Flushes the memory buffer and performs a hard-disk write for all work areas.

* **dbCreate(`<cFile>, <aStruct>, [<cRDD>], [<lKeepOpen>], [<cAlias>], [<cDelimArg>], [<cCodePage>], [<nConnection>]`) *➜* `<lSuccess>`**        
4-th param is boolean flag indicating if file should stay open (any boolean value will enable this behavior). 5-th is alias and if not given then WA is open without alias.
* **dbCreateIndex(`<cIndexName>, <cKeyExpr>, <bKeyExpr>, [<lUnique>]`) *➜* NIL**         

* **dbDelete() *➜* NIL**         
Mark a record for deletion in a database. In network enabled applications record lock is required before invoke dbDelete()

* **dbDrop() *➜***    
depreciated! use 'hb_dbDrop()' instead.

* **dbEdit(`[<nTop>], [<nLeft>], [<nBottom>], [<nRight>], [<acColumns>], [<cUserFunction>], [<acColumnSayPictures> | <cColumnSayPicture>], [<acColumnHeaders>|<cColumnHeader>], [<acHeadingSeparators>|<cHeadingSeparator>], [<acColumnSeparators>|<cColumnSeparator>], [<acFootingSeparators>|<cFootingSeperator>], [<acColumnFootings>|<cColumnFooting>]`) *➜* lResult**         
Returns `.T.` or `.F.` if no dbf is open or invalid column specified.   
Detailed documentation of this function can be found at [this link of **Harbour Reference Guide.**](https://harbour.github.io/doc/clc53.html#dbedit)

* **dbEval(`<bBlock>, [<bForCondition>], [<bWhileCondition>], [<nNextRecords>], [<nRecord>], [<lRest>]`) *➜* NIL**         
evaluates `<bBlock>` for all records in the current work area. A matching scope can be defined with `<bFor>/<bWhile>` blocks.

* **dbExists() *➜* lExists**         
depreciated! use 'hb_dbExists()' instead.

* **Dbf() *➜* cAlias**         
returns the alias name of the currently selected work area. Compatibility function superseded by the Alias() 

* **dbFieldInfo(`<nInfoType>, <nFieldPos>`) -*➜* xFieldInfo**         
returns a field information from the replaceable database driver (RDD). Refer to 'dbinfo.ch' and 'dbstruct.ch' header files for available `<nInfoTypes>`.

* **dbFileGet(`<nFieldPos>, <cTargetFile>, <nMode>`) *➜* lSuccess**         
`<nFieldPos>` is the position of the field in the database file, `<cTargetFile>` is the name of the file where the field data will be written, including an optional drive, directory and extension. If `<cTargetFile>` does not exist, it is created. If it exists and can be opened in exclusive mode the file is written to without warning or error. (check NetErr()).      
`<nMode>` can be: 1=APPEND or 0=OVERWRITE (default).

* **dbFilePut(`<nFieldPos>, <cSourceFile>`)*➜* lSuccess**         
Insert the contents of a file into a field. `<nFieldPos>` is the position of the field in the database file, `<cSourceFile>` is the name of the file containing the data to insert, including an optional drive, directory and extension. If the file does not exist, RTE occurs. NetErr() could checked for other errors.

* **dbFilter() *➜* cFilter**         
returns a character string containing the filter expression of a work area, or a null string ("") when no filter is set.

* **DbfSize() *➜* nSize**         
returns the size of a dbf file opened in current wrkarea or 0 if no dbf is opened.

* **dbGoBottom() *➜* NIL**         
moves to the last logical record in the current work area.

* **dbGoTo(`<nRecno>`) *➜* NIL**         
Position record pointer to a specific identity which for Xbase `.dbf`s is record number. In other data formats, `<xIdentity>` is the unique primary key value.

* **dbGoTop() *➜* NIL**         
Move to the first logical record.

* **dbInfo(`<nInfoType>, [<expNewSetting>]`) *➜* uCurrentSetting**         
return and optionally change information about a database file opened in a work area. `<nInfoType>` determines the type of information, as specified by constants defined in the `dbinfo.ch` header file. Not all constants are supported for all RDDs.

* **dbOrderInfo(`<nInfoType>, [<cIndexFile>], [<cOrder> | <nPosition>], [<expNewSetting>]`) *➜* uCurrentSetting**         
return and optionally change information about orders and index files. Refer to 'dbinfo.ch' header file for more.

* **dbRecall() *➜* NIL**         
removes the deletion flag from a record marked as deleted. Requires record lock if shared (network) is enabled.

* **dbRecordInfo(`<nInfoType>, [<nRecord>], [<expNewSetting>]`) *➜* uCurrentSetting**         
return and optionally change information about a record. See 'dbInfo()' and 'dbinfo.ch' for more.

* **dbReindex() *➜* NIL**         
rebuilds all open indexes in the current work area.

* **dbRelation(`<nRelation>`) *➜* cLinkExpression**         
returns a character string containing the relation expression specified with `<nRelation>`, or a null string ("") when no relation exists for `<nRelation>`. 

* **dbRename(`<cTable> [,<cIndex>], <cNewName>, [<cRDD>], [<nConnect>]`) *➜* <lOK>**         
Refer to 'hb_dbRename()' for more.

* **dbRLock(`[<nRecno>]`) *➜* lSuccess**         
If `<nRecno>` is not given, all active record locks are removed and the current record is locked. When `<nRecno>` is given, the function places a lock on this record and adds it to the list of active record locks. This list can be retrieved with function 'DbRLockList()'.

* **dbRLockList() *➜* aRecordLocks**         
returns a list of locked records in the database work area.

* **dbRSelect(`<nRelation>`) *➜* nWorkArea**         
returns the work area number of the relation specified with `<nRelation>` or zero if no relation is defined. 

* **dbRUnlock(`[<nRecno>]`) *➜* NIL**         
releases record lock for `<nRecno>`. If no `<nRecno>` is passed function, all active record locks are released. (same as 'DbUnlock()').

* **dbSeek(`<expKey>, [<lSoftSeek>], [<lFindLast>]`) *➜* lFound**  
     `<expKey>` is a value of any type that will be searched and specifies the key value (index key)
     associated with the desired record. If such a record is found, it becomes the current record and
     the function returns true (.T.); otherwise, it returns false (.F.).\
     Searching is performed on logical records which are considered in indexed order.
     If a filter is set, only records which meet the filter condition are considered.
     If the work area has more than one active index, the operation uses the controlling order as set
     by dbSetOrder() or the SET ORDER command.

     `<lSoftSeek>` is an optional logical value that specifies whether a
     soft seek is to be performed.  This determines how the work area is
     positioned, **if the specified key value is not found**, as follows:
     - for a normal not soft seek (i.e. when `lSoftSeek=.F.`), the work area is positioned to LASTREC() + 1 and EOF() returns true (.T.)
     - for a soft seek (`lSoftSeek=.T.`), the work area is positioned to the first
     record whose key value is greater than the specified key value.  If no
     such record exists, the work area is positioned to LASTREC() + 1 and
     EOF() returns true (.T.). If `<lSoftSeek>` is omitted, the current global `_SET_SOFTSEEK` setting is
     used.

     `<lLast>` is an optional logical value that can specified as true (.T.) to seek the last occurrence of
     the specified key value.  False (.F.), the default, seeks the first
     occurrence. Note: This parameter may not supported in all RDDs.

* **dbSelectArea(`<nArea>|<cAlias>`) *➜* NIL**         
selects `<nArea>` or `<cAlias>` and set it as current work area.

* **dbSetDriver(`[<cRddName>]`) *➜* cPreviousRDD**         
retrieves and/or selects the default replaceable database driver. 

* **dbSetFilter(`[<bCondition>], [<cCondition>]`) *➜* NIL**         
sets a filter condition in form of the code block <bCondition>. If `<bCondition>` is NIL (empty), it clears any active filter.

* **dbSetIndex(`<cIndexName>`) *➜* NIL**         
Opens an index file, it does not change the controlling index, unless it is the first index to open. 

* **dbSetOrder(`<nOrdernum>`) *➜* NIL**         
Selects the controlling index.

* **dbSetRelation(`<nArea> | <cAlias>, <bRelation>, <cRelation>, [<lScoped>]`) *➜* NIL**         
relates a parent work area with the child work area `<nArea>` or `<cAlias>`. Existing relations remain active.

* **dbSkip(`<nRecords>`) *➜* NIL**         
Positive values for `<nRecords>` move the record pointer forwards (towards the end of file), negative values move it backwards. The default value is 1.

* **dbStruct() *➜* aStruct**         
returns a two-dimensional array of four columns, filled with structural information of a database. See 'DBSTRUCT.CH' for more.

* **dbTableExt() *➜* cFileExtension**         
returns the default database file extension of the current RDD, f.e. `.dbf`.

* **dbUnlock() *➜* NIL**         
releases all file and record locks, in the current work area.

* **dbUnlockAll() *➜* NIL**         
releases all file and record locks, in all opened work areas.

* <a name="dbUseArea"></a>**dbUseArea(`[<lNewArea>], [<cRddName>], <cDatabase>, [<cAlias>], [<lShared>], [<lReadOnly>], [cCodePage], [nConnection]`) *➜* lSuccess**         
This function is same, in functionality, with the standard `USE` command but quite more efficient.
Returns `.T.` on sucess, otherwise `.F.`

* **DefPath() *➜* cDefaultPath**         
returns the current default path, if it has been set, or empty string otherwise. synonym to `__DefPath()`.

* **Deleted() *➜* lDeleted**         
returns .T. or .F. if the current record is marked for deletion or not.

* **DeleteFile(`<cFileName>`) *➜* nErrorCode**         
returns zero on success or a numeric error code on failure. 

* **Descend(`<exp>`) *➜* ValueInverted**         
returns an inverted expression of the same data type as the `<exp>`, except for dates which return a numeric value. A Descend() of `CHR(0)` always returns `CHR(0)`.

* **DevOut(`<exp>, [<cColorString>]`) *➜* NIL**         

* **DevOutPict(`<exp>, <cPicture>, [<cColorString>]`) *➜* NIL**         

* **DevPos(`<nRow>, <nCol>`) *➜* NIL**         

* **DirChange(`<cDir>`) *➜* nResult**         
Change the current DOS directory. `<cDir>` is the name of the directory to change to, including the drive. Returns `0` if successful or `-1` if there is an argument error or the `DOS error` code otherwise.

* <a name="directory"></a>**Directory(`<cDirSpec> [, <cAttributes>]`) *➜* aDirectory**         
returns an array of subarrays with filenames matching to `<cDirSpec>` filter.   
Each subarray has the structure: `{cF_NAME, nF_SIZE, dF_DATE, cF_TIME, cF_ATTR}`.   
Wildcards are allowed in `<cDirSpec>`, e.g: `"*.txt"` or `"*.tx?"`.   
If `<cDirSpec>` is omitted, the default value is `"*.*"` (all files).   
See also: [**hb_Directory()**](./hb_D/#hb_Directory)

* **DirRemove(`<cDirName>`) *➜* nSuccess**         
removes a specified directory. Returns `0` if successful or `-1` if there is an argument error. Otherwise, the `DOS error` code. Note that you must have sufficient rights to delete a directory. A directory must be empty in order to be deleted.

* **DiskChange(`<cDrive>`) *➜* lSuccess**         
returns true (.T.) if successful; otherwise, it returns false (.F.). `<cDrive>` specifies the letter of the disk drive to change to.

* **DiskName() *➜* cDrive**         
Returns the letter of the current DOS drive, without a trailing colon.

* **DiskSpace(`[<nDrive>]`) *➜* nBytes**         
returns the number of bytes of empty space on the specified disk drive. `<nDrive>` is the number of the drive to query, where one is drive A, two is B, three is C, etc. The default is the current DOS drive if `<nDrive>` is omitted or specified as zero.

* **DispBegin() *➜* NIL**         

* **DispBox(`<nTop>, <nLeft>, <nBottom>, <nRight>, [<cnBoxString>], [<cColorString>]`) *➜* NIL**         

* **DispCount() *➜* nDispCount**         

* **DispEnd() *➜* NIL**         

* **DispOut(`<exp>, [<cColorString>]`) *➜* NIL**         

* **DispOutAt(`<nRow>, <nCol>, <expression> [, <cColor>]`) -*➜* NIL**         
writes a single value to the screen at speficic position, but is not affected by `SET ALTERNATE`.

* **DMY(`[<dDate>][, <lMode>]`) *➜* cDateString**         
Returns the date as a string in `DD Month YY` format.

* **DOSError(`[<nNewOsCode>]`) *➜* nOsCode**         

* **DoW(`<dDate>`) *➜* nDay**         
returns the day of the week as a number between `1` and `7` or `0` if `<dDate>` is empty. The first day of the week is `1` (Sunday) and the last day is `7` (Saturday).

* **DoY(`[<dDate>]`) *➜* nDayOfYear**         
returns a calendar day number that specifies which day of the year `<dDate>` represents. If dDate is NULL, the system date is used. An empty or invalid date returns `0`.

* **DToC(`<dDate>`) *➜* cDate**         
converts a date value to string. returned value is formatted in the current date format (default: `mm/dd/yy`).  A null date returns a string of spaces equal in length to the current date format.   
<u>NOTE:</u> The result is affected by the current SET DATE/SET DATE FORMAT and SET EPOCH settings, which may lead to unexpected/incorrect results. For conversions between DATE to CHARACTER and vice-versa, use DtoS()/StoD() that are independent of those settings.

* **DToS( `<dDate>` ) *➜* cDate**         
returns a character string in `YYYYMMDD` format. If `<dDate>` is empty returns an eight spaces long string.     
Back to [[Home]]   