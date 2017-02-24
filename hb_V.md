[[Home]]    

* **hb_Val( `<cStr> [, <nLen>` ] ) → nVal**        
similar to Val() but set length for numeric result to passed string length or `<nLen>` parameter if is large enough. 

* **hb_ValToExp( `<xVal>` ) → cExp**       
converts a value of any type (including complex types) into a string for serialization. The returned string `cExp` can be evaluated (f.e. with the macro operator &) to obtain the original value.

* **hb_ValToStr( `<xValue>` ) → cText**         
converts a value of any type into a human readable string expression. Complex types are converted to an empty string.

* **hb_Version( `[<n>]` ) → xVersion**        
retruns Harbour version info. where `<n>` can be: 2 => HB_VERSION_MAJOR (num), 3 => HB_VERSION_MINOR (num), empty => detailed version descriptor (string) (see 'hbver.ch' for more).

-------
* **hb_vfAttrGet( `<cFileName>, @<nAttr>` ) → lOk**      

* **hb_vfAttrSet( `<cFileName>, <nAttr>` ) → lOk**      

* **hb_vfClose( `<pHandle>` ) → lOk**      

* **hb_vfCommit( `<pHandle>` ) → NIL**          

* **hb_vfConfig( `<pHandle>, <nSet>, [ <nParam> ]` ) → <nResult>**     

* **hb_vfCopyFile( `<cFileSrc>, <cFileDst>` ) → nResult**        
returns `0` on success, nFError on failure.    
If `<cDestinationFile>` exists, it will be overwritten, unless it is "read only",   
in which case hb_vfCopyFile() will fail with -1.  (see also: `hb_FCopy()`)


* **hb_vfDirectory( `[<cDirSpec>], [<cAttr>]` ) → aDirectory**      
returns an array of files matching the `<cDirspec>` and `[<cAttributes>]` (if any) filters. The structure of array is  identical to that of Directory() except of the `F_DATE` element, which is a `timestamp` value type (T) whereas in Directory() it is a `date` (D).

* **hb_vfDirExists( `<cDirName>` ) → lExists**       

* **hb_vfDirMake( `<cDirName>` ) → nSuccess**      

* **hb_vfDirRemove( `<cDirName>` ) → nSuccess**        
attempts to remove `<cDirName>`. It returns `0` on success otherwise `-1`. If `<cDirName>` is in use by other application or it is not empty hb_vfDirRemove() will fail with `-1`.

* **hb_vfDirSpace( `<cDirName>, [<nInfoType>]` ) → nFreeSpace**       

* **hb_vfEof( `<pHandle>` ) → lEOF**        

* **hb_vfErase( `<cFileName>` ) → nResult**      
Attempts to erase (delete) the file `<cFileName>`. Returns 0 (zero) on success, -1 on failure.   
NOTE: does NOT accept wildcards! (if you need to use wildcards, see [[hb_FileDelete()|hb_F]])

* **hb_vfExists( `<cFileName> [, @<cDestFileName>]` ) → lExists**       
checks if `<cFileName>` exists. Wildcards are NOT supported, recognizes hidden and/or system files. If `<cFileName>` does not include a path, then it searches (with this order): the current directory, the directory set by SET DEFAULT, the directories listed in the SET PATH setting.

* **hb_vfFlush( `<pHandle>, [<lDirtyOnly>]` ) → NIL**       

* **hb_vfFromSocket( `<pSocket>` ) → pFile**       
converts socket created by socket open into TCPIP virtual file which works just like files created by hb_vfOpen( "tcp:...", ... )

* **hb_vfHandle( `<pHandle>` ) → nOsHandle**         

* **hb_vfLink( `<cExistingFileName>, <cNewFileName>` ) → nSuccess**   
Creates a [Hard Link](https://en.wikipedia.org/wiki/Hard_link) between an existing file and a new file. Under MS Windows, is only supported on the NTFS file system, and only for files, not directories.
      

* **hb_vfLinkRead( `<cFileName>` ) → cDestFileName> | "" (empty string)**        

* **hb_vfLinkSym( `<cTargetFileName>, <cNewFileName>` ) → nSuccess**         
Creates a <a href="https://en.wikipedia.org/wiki/Symbolic_link" target="_blank" rel="noopener">Symbolic Link</a> with the name `<cNewFileName>`, that points to `<cTargetFileName>`    
**NOTE 1:** Symbolic Link creation under MS Windows OS, is supported only on Vista and later versions.    
**NOTE 2:** Application must be run with *Administrator* privileges, otherwise the function will fail to create symbolic link.   


* **hb_vfLoad( `<cFileName>, [ <nMaxSize> ]` ) → cFileBody | NIL**        

* **hb_vfLock( `<pHandle>, <nStart>, <nLen>, [ <nType> ]` ) → lOk**     

* **hb_vfLockTest( `<pHandle>, <nStart>, <nLen>, [ <nType> ]` ) → nPID | 0 (nolock) | -1 (err)**

* **hb_vfOpen( `[@]<cFileName>, [ <nModeAttr> ]` ) → pHandle | NIL**    

* **hb_vfRead( `<pHandle>, @<cBuff>, [ <nToRead> ], [ <nTimeOut> ]` ) → nRead**        

* **hb_vfReadAt( `<pHandle>, @<cBuff>, [ <nToRead> ], [ <nAtOffset> ]` ) → nRead**        

* **hb_vfReadLen( `<pHandle>, <nToRead>, [ <nTimeOut> ]` ) → cBuffer**       

* **hb_vfRename( `<cFileSrc>, <cFileDst>` ) → nResult**        

* **hb_vfSeek( `<pHandle>, <nOffset>, [ <nWhence> ]` ) → nOffset**        

* **hb_vfSize( `<pHandle> | <cFileName> [, <lUseDirEntry> ]` ) → nSize**          

* **hb_vfTempFile( `@<cFileName>, [ <cDir> ], [ <cPrefix> ], [ <cExt> ], [ <nAttr> ]` ) → pHandle> | NIL**   
creates temp file and stores the name of created file into (by ref) `cFileName`.

* **hb_vfTimeGet( `<cFileName>, @<tsDateTime>` ) → lOk**      

* **hb_vfTimeSet( `<cFileName>, <tsDateTime>` ) → lOk**         

* **hb_vfTrunc( `<pHandle>, [ <nAtOffset> ]` ) → lOk**             

* **hb_vfUnlock( `<pHandle>, <nStart>, <nLen>` ) → lOk**          

* **hb_vfWrite( `<pHandle>, <cBuff>, [ <nToWrite> ], [ <nTimeOut> ]` ) → nWritten**      

* **hb_vfWriteAt( `<pHandle>, <cBuff>, [ <nToWrite> ], [ <nAtOffset> ]` ) → nWritten**     

[[Home]]    
