Back to [[Home]]   
* **HardCR(`<cString>`) *➜* cConvertedString**       
returns `<cString>` with all all soft carriage returns (`Chr(141)`) replaced with hard carriage returns (`CHR(13)`).
(Soft carriage returns are added by 'MemoEdit()' when lines wrap.)

* **Header() *➜* nBytes**         
returns the number of bytes in the header of the current database file or `0` if no file is used.

#
### HiPer-SEEK (Fast Text Search) functions
“The HiPer-SEEK system is a set of functions, which create and maintain index files, enabling the rapid search of textual data. The HiPer-SEEK functions can be used to index and search any character based information the application can access.”

I leave here this one-line list (as found into [**`hsx.c`**](https://github.com/harbour/core/blob/edbafd4e1dad68784566dbbd48c9068ba772bf63/src/rdd/hsx/hsx.c#L1700) harbour source file, slightly edited as needed to be read easier), to be used as reminder and quick reference. For a detailed documentation, please visit the [**«Harbour for beginners»**](http://www.kresin.ru/en/hrbfaq_3.html#Doc13_14) page by Alexander Kresin. …

* **hs_Create(`<cFile>, <nBufSize>, <nKeySize>, <lCase>, <nFiltSet>, <xExpr>`) --> nHandle**   
   Creates a new, empty HiPer-SEEK index file. Returns (numeric) handle to created index-file or a negative error-code value (`< 0`) on failure.
	
* **hs_Open(`<cFile>, <nBufSize>, <nOpenMode>`) --> nHandle**   
   Opens an existing HiPer-SEEK index file. Returns (numeric) handle to opened index-file or negative error-code value `< 0` on failure.
	
* **hs_Close(`<hIndex>`) --> nResult**   
   Closes a previously opened HiPer-SEEK index file. Returns 1 (OK) on success or negative error-code value `< 0` on failure.
	
* **hs_Index(`<cFile>, <cExpr>, <nKeySize>, <nOpenMode>, <nBufSize>, <lCase>, <nFiltSet>`) --> nHandle**   
   Creates and populates a new HiPer-SEEK index. Returns (numeric) handle to created index-file or error-code value `< 0`.
	
* **hs_Add(`<hIndex>, [<xExpr>], [lDel]`) --> nRecNo***   
   Adds a text string entry to a HiPer-SEEK index file. Returns the record number corresponding to added key or errorcode value `< 0` on failure.
	
* **hs_Replace(`<hIndex>, [<xExpr>], <nRecNo>, [lDel]`) --> nResult**   
   Replaces current HiPer-SEEK index entry with a new value. Returns `1` (OK) on success or error-code negative value `< 0` on failure.
	
* **hs_IfDel(`<hIndex>, <nRecNo>`) --> nStatus**   
   Determines if a HiPer-SEEK record is marked as deleted. Returns {0=NOT DELETED| 1=DELETED} or a negative error-code value `< 0` on failure.
	
* **hs_Delete(`<hIndex>, <nRecNo>`) --> nResult**   
   Deletes specifed index record from HiPer-SEEK index file. Returns 1 (OK) on success or an error-code negative value `< 0` on failure.
	
* **hs_Undelete(`<hIndex>, <nRecNo>`) --> nResult**   
   Unmarks the specified HiPer-SEEK record as being deleted. Returns 1 (OK) on success or a negative error-code value `< 0` on failure.
	
* **hs_KeyCount(`<hIndex>`) --> nRecords**   
   Returns the number of entries in a HiPer-SEEK index. Returns the number of indexed records or negative error-code value `< 0` on failure.
	
* **hs_Set(`<hIndex>, <cExpr>`) -->  nResult**   
   Sets up parameters for a subsequent hs_Next() call. Returns 1 (OK) on success or negative error-code value `< 0` on failure.
	
* **hs_Filter(`<cIndex>, <cVal>, [xRealExp], [nBufSize], [nOpenMode]`) --> nRecMatch**   
   Sets a WA RM filter using a HiPer-SEEK index. Returns number of matching records.

* **hs_Next(`<hIndex>`) --> nRecNo**   
   Searches a HiPer-SEEK index file for first/next match. Returns the found record number (or 0 if nothing found), or negative error-code value `< 0` on failure.

* **hs_Verify(`<hIndex>, <bSource>, <cValue>, <nType>`) --> nResult** (syntax 1)   
   (see below)
* **hs_Verify(`<bSource>, <cValue>`) --> lResult** (syntax 2)   
   Verifies hs_Next() hit against code block expression. Returns either {0|1} ({NO|YES} VERIFIED) or negative error-code value `< 0` on failure when first syntax used, or Boolean TRUE/FALSE, if the second syntax used.
				
* **hs_Version() --> cVersion** 