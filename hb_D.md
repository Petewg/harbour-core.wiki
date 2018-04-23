:back: [[Home]]    
* **hb_Date(`[<nYear>, <nMonth>, <nDay>]`) *➜* dDate**    
Harbour extension to the Date() function that returns a date value from the supplied day, month and year values. If any of them is invalid or missing, an empty date is returned. If none of them is supplied, the current date is returned.

* **hb_DateTime(`[<nYear>, <nMonth>, <nDay>, <nHour>, <nMinute>, <nSecond>, <nFragment>]`) *➜* tTimeStamp**     
Returns a timestamp value from the supplied day, month, year, hour, minute, second and second-fragment values. If none of them is supplied, the current date and time is returned.

* **hb_DtoC(`<dDate>|<tTimeStamp> [, <cDateFormat>]`) *➜* cDate**      
Harbour extension to the DtoC() function. It converts a date value `<dDate>` (or the date value of `<tTimeStamp>`) to a string. If no date format is supplied the `_SET_DATEFORMAT` format will be used.

* **hb_DtoT(`<dDate> [, <cnTime>]`) *➜* tTimeStamp**     
returns a `timestamp` from the date and time values. `<dDate>` is a date value and `<cnTime>` is the time part and could be a number (as from Seconds()) or a string (as from Time()), (see time string format).

----
* **hb_dbCreateTemp(`<cAlias>, <aStruct>, <cRDD>, <cCodePage>, <nConnection>`) *➜* lSuccess**        
Generates and opens a new `.dbf` file with a temporary filename in exclusive mode, deletes it automatically when closed. All indexes created for this table, should ideally have the temporary flag on, so those get deleted too, when closed.

* **hb_dbDetach(`[<nWorkArea>|<cAlias>], [<xCargo>]`) *➜* lSuccess**     
detach workarea from current thread and move it to special hidden holder. Before detaching all relations (parent and child) to detached workarea are cleared.

* **hb_dbDrop(`<cDbf>, [<cIndex>], [<cRDD>], [<nConnection>]`) *➜* lSuccess**      
Deletes database files and/or indexes. To delete a `<cIndex>` only, `<cDbf>` must defined as empty string `""`, otherwise RTE occurs.

* **hb_dbExists(`<cDbf>, [<cIndex>], [<cRDD>], [<nConnection>]`) *➜* lExist**     
Checks if `<cDbf>` and/or `<cIndex.` exists. To check for a `<cIndex>` only, `<cDbf>` must defined as empty string `""`, otherwise RTE occurs.

* **hb_dbGetFilter() *➜* bCode|NIL**      
returns codeblock used as work area filter or NIL.

* **hb_dbPack(`[<bBlock>, [<nEvery>]`) *➜* NIL**         
packs (i.e. physically removes records marked for deletion) a `.dbf` opened in current work area. `<bBlock>` is a code Block to execute for every record or every `<nEvery>` records.

* **hb_dbRename(`<cDbf>, [<cIndex>], <cNewName> [<cRDD>], [<nConnection>]`) *➜* lSuccess**      
Renames a .dbf and/or index. To rename a `<cIndex>` only, `<cDbf>` must defined as empty string `""`, otherwise RTE occurs.

* **hb_dbRequest(`[<cAlias>], [<lFreeArea>], [<@xCargo>], [<lWait>]`) *➜* lSuccess**      
restores area from the holder (see `hb_dbDetach()`) and attach it to calling thread. 

* **hb_dbZap() *➜* NIL**    
zaps (i.e physically removes all records of) a `.dbf` file opened in current work area.
---
* **hb_Default(`<@xVar>, <xValue>`) *➜* NIL**      
Sets the value of `<xVar>` to `<xValue>` **if either** `<xVar>` value is NIL or the types of both values doesn't match. `<xVar>` must passed by refernce!

* **hb_DefaultValue(`<xValue>, <xDefaultValue>`) *➜* xReturn**      
returns `<xDefaultValue>` if `<xValue>` is NIL or different type of `<xDefaultValue>`, otherwise returns `<xValue>`. It's similar to hb_Default() but **not** modifying the variable.

* **hb_Deserialize( `<cSerialized>, [<cCdpIN>], [<cCdpOUT>]` ) *➜* xValue**   
reconstructs the `<cSerialized>` byte sequence, previously created (serialized) by [[hb_Serialize()|hb_S]], and returns the data in their original structure, (f.e. array, timestamp, object etc).   
The optional parameters `<cCdpIN>` and `<cCdpOUT>`, if defined, are used for code-page translation in serialization and de-serialization operations. By default `VM's` code-page is used.

* **hb_DirBase() *➜* cDirName**        
returns the application's executable base directory (program statrtup directory).

* **hb_DirBuild(`<cDir>`) *➜* lSuccess**      
attempts to create (or to validate the existence of) the given `<cDir>` directory hierarchy, by recursively adding (if it doesn't already exist) a new path after creating the parent directory. f.e.: *`hb_DirBuild("sub1/sub2/sub3/")`* will create successively, "sub1" (if it doesn't exist), afterwards "sub2" under (or inside)  "sub1", afterwards "sub3" under "sub2".    
It returns `.T.` when the directory hierarchy, either exists or was successfully created. Otherwise returns `.F.`   

* <a name="hb_DirCreate"></a>**hb_DirCreate(`<cDir>`) *➜* nSuccess**     
attempts to create `<cDir>`. returns `0` on success, or a `nFError` code on failure.

* **hb_DirDelete(`<cDir>`) *➜* nSuccess**         
attempt to delete `<cDir>`. returns `0` on success, or a `nFError` code on failure.

* <a name="hb_Directory"></a>**hb_Directory(`<cDirSpec>, [<cAttributes>]`) *➜* aDirectory**      
Returns an array of files matching the `<cDirspec>` and `<cAttributes>` (if any) filters. The structure of array is identical to that of [**'Directory()'**](./D#directory) except of the `F_DATE` element, which is a `timestamp` value type (`T`) whereas in *'Directory()'* it is a date (`D`).

* **hb_DirExists(`<cDir>`) *➜* lExists**          
checks if `<cDir>` exists. Note: it won't work with wild-cards.       
returns `.T.` if `<cDir>` exists, otherwise `.F.` 

* **hb_DirRemoveAll(`<cDir>`) *➜* lResult**     
This function attempts to remove entire `<cDir>` directory.    
<u>❗️**Warning**❗️</u> Since this function removes recursively whole directories along with their contents, be extremely careful while using it.   
   For example, invoking this function like:   
   ```Harbour
       hb_DirRemoveAll( hb_ps() )
   ```    
   can remove all files and directories (**even those marked as *hidden, system or read-only***) from current working disk! 

* **hb_DirScan(`<cPath>, [<cFileMask>], [<cAttr>]`) *➜* aFiles**        
similar to 'hb_Directory()' (refer to it for more..) with the difference that it scans not only `<cPath>` but also all subdirectories below `<cPath>` (recursively).

* **hb_DirSepAdd(`<cDir>`) *➜* cDir**        
returns `<cDir>` with a path separator added to the end of it. (if `<cDir>` already has an ending path separator, nothing added). see also: hb_DirSepDel().

* **hb_DirSepDel(`<cDir>`) *➜* cDir**        
returns `cDir` **without** path separator at the end of it (if any). The inverse function of *'hb_DirSepAdd()'*.

* **hb_DirSepToOS(`<cFileName>`) *➜* cFileName**         
replaces the path separators (if any) into `<cFileName>` with appropriate ones for the O/S used. e.g.: with `/` for *nix, `\` for Win.

* **hb_DirTemp() *➜* tempDir**       
returns the full name of temp dir including drive letter and a trailing path-separator (similar to *'hb_GetEnv("temp")'* which has no trailing path-separator).

* **hb_DirUnbuild(`<cDir>`) *➜* lSuccess**         
attempts to remove `<cDir>` and all subdirectories inside it.      
the operation acts down-to-top, i.e. at first, attempts to delete the lowermost subdirectory. If succeeds, will continue deleting upper directories until either all subdirectories (including topmost) have been deleted, in which case it will return `.T.`, or until a subdirectory cannot be deleted, for some reason (e.g. because it is not empty or is read-only et.c.) and hence it will return `.F.`      
(might be seen as the inverse of hb_DirBuild())

* **hb_DiskSpace([`<cDrive>`] [,`<nType>`]) *➜* nDiskbytes**       
returns the free space (in bytes) of `<cDrive>` (default: current working drive) or **the type** of space specified by `<nType>`.   
   Supported types:      

     |nType|Returned value|   
     |:---:|:---|   
     |HB_DISK_AVAIL| *➜* available disk space|
     |HB_DISK_FREE| *➜* free space (similar to above)|
     |HB_DISK_USED| *➜* used disk space|
     |HB_DISK_TOTAL| *➜* total disk space|     
          
    See *fileio.ch* header file. See also: hb_vfDirSpace() with similar syntax.

* **hb_DispBox(`<nTop>,<nLeft>,<nBottom>,<nRight>,[<cBoxChars>],[<cnColor>]`) *➜* NIL**         
displays a box at `<nTop>, <nLeft>, <nBottom>, <nRight>` drawn using `<cBoxChars>` or defaults box-chars and optionally colored with `<cnColor>` which can be either a color template string or numeric color values.

* **hb_DispOutAt(`<nRow>, <nCol>, <expression> [, <cColor>]`) *➜* NIL**     
Displays the value of `<expression>` at specific **screen** position, without altering current cursor position
(and this is the main difference of hb_DispOutAt() from *DispOutAt()* function).    
Does not affected by `SET ALTERNATE` setting, which means that output is always directed to screen.

* **hb_DispOutAtBox(`<nRow>, <nCol>, <expression> [, <cColor>]`) *➜* NIL**        
Same as hb_DispOutAt(), but draws with the attribute HB_GT_ATTR_BOX, so we can use it to draw graphical elements.

:back: [[Home]]    