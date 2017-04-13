[**:back:  Home**](./Home)   


* **hb_Val( `<cStr> [, <nLen>` ] ) *➜* nVal**        
similar to Val() but set length for numeric result to passed string length or `<nLen>` parameter if is large enough. 

* **hb_ValToExp( `<xVal>` ) *➜* cExp**       
converts a value of any type (including complex types) into a string for serialization. The returned string `cExp` can be evaluated (f.e. with the macro operator &) to obtain the original value.

* **hb_ValToStr( `<xValue>` ) *➜* cText**         
converts a value of any type into a human readable string expression. Complex types are converted to an empty string.

* **hb_Version( `[<n>]` ) *➜* xVersion**        
retruns Harbour version info. where `<n>` can be: 2 => HB_VERSION_MAJOR (num), 3 => HB_VERSION_MINOR (num), empty => detailed version descriptor (string) (see 'hbver.ch' for more).

-------

## [Harbour FILE IO functions](https://github.com/harbour/core/blob/master/src/rtl/vfile.c) 
* **hb_vfAttrGet( `<cFileName>, [@<nAttr>]` ) *➜* lOk**  
retrieves the file attributes of `<cFileName>` and store them into `<nAttr>` variable that must be passed by reference.   
This `<nAttr>` value is a bitwise combination of all file attribute flags that have been set for the file.
* **hb_vfAttrSet( `<cFileName>, <nAttr>` ) *➜* lOk**     
attempts to set the `<nAttr>` flag(s) for file `<cFileName>`. returns TRUE on success, otherwise FALSE (i.e. when failed to set new attributes).   
     - For a complete list of file attributes supported by both the above functions,   
             see the [File attributes flags] section into [fileio.ch](https://github.com/harbour/core/blob/master/include/fileio.ch)   


* **hb_vfClose( `<pHandle>` ) *➜* lOk**      

* **hb_vfCommit( `<pHandle>` ) *➜* NIL**          

* **hb_vfConfig( `<pHandle>, <nSet>, [ <nParam> ]` ) *➜* <nResult>**     

* **hb_vfCopyFile( `<cFileSrc>, <cFileDst>` ) *➜* nResult**        
returns `0` on success, nFError on failure.    
If `<cDestinationFile>` exists, it will be overwritten, unless it is "read only",   
in which case hb_vfCopyFile() will fail with -1.  (see also: `hb_FCopy()`)


* **hb_vfDirectory( `[<cDirSpec>], [<cAttr>]` ) *➜* aDirectory**      
returns an array of files matching the `<cDirspec>` and `[<cAttributes>]` (if any) filters. The structure of array is  identical to that of Directory() except of the `F_DATE` element, which is a `timestamp` value type (T) whereas in Directory() it is a `date` (D).

* **hb_vfDirExists( `<cDirName>` ) *➜* lExists**       

* <a name="vfDirmake"></a>**hb_vfDirMake( `<cDirName>` ) *➜* nSuccess**      
attempts to create `<cDirName>`. It returns `0` on success otherwise `-1`.   
See also: [hb_DirCreate()](./hb_D/#dircreate)

* **hb_vfDirRemove( `<cDirName>` ) *➜* nSuccess**        
attempts to remove `<cDirName>`. It returns `0` on success otherwise `-1`. If `<cDirName>` is in use by other application or it is not empty hb_vfDirRemove() will fail with `-1`.

* **hb_vfDirSpace( `<cDirName>, [<nInfoType>]` ) *➜* nFreeSpace**       

* **hb_vfEof( `<pHandle>` ) *➜* lEOF**        

* <a name="vfErase"></a>**hb_vfErase( `<cFileName>` ) *➜* nResult**      
attempts to remove (delete) file `<cFileName>` from disk.   
returns zero `0` on success, `-1` on failure. See also: [hb_FileDelete()](./hb_F/#filedelete)

* <a name="vfExist"></a>**hb_vfExists( `<cFileName> [, @<cDestFileName>]` ) *➜* lExists**       
checks if `<cFileName>` exists. Wildcards are NOT supported, recognizes hidden and/or system files. If `<cFileName>` does not include a path, then it searches (with this order):    
**1st)** into current directory, **2nd)** into directory set by `SET DEFAULT` setting, **3rd)** into directories listed in the `SET PATH` *Harbour* setting (not to be confused with `PATH` envar).   
See also: [hb_FileExists()](./hb_F/#fileexist)

* **hb_vfFlush( `<pHandle>, [<lDirtyOnly>]` ) *➜* NIL**       

* **hb_vfFromSocket( `<pSocket>` ) *➜* pFile**       
converts socket created by socket open into TCPIP virtual file which works just like files created by hb_vfOpen( "tcp:...", ... )

* **hb_vfHandle( `<pHandle>` ) *➜* nOsHandle**         

* **hb_vfLink( `<cExistingFileName>, <cNewFileName>` ) *➜* nSuccess**   
Creates a [Hard Link](https://en.wikipedia.org/wiki/Hard_link) between an existing file and a new file. Under MS Windows, is only supported on the NTFS file system, and only for files, not directories.
      

* **hb_vfLinkRead( `<cFileName>` ) *➜* cDestFileName> | "" (empty string)**        

* **hb_vfLinkSym( `<cTargetFileName>, <cNewFileName>` ) *➜* nSuccess**         
Creates a <a href="https://en.wikipedia.org/wiki/Symbolic_link" target="_blank" rel="noopener">Symbolic Link</a> with the name `<cNewFileName>`, that points to `<cTargetFileName>`    
**NOTE 1:** Symbolic Link creation under MS Windows OS, is supported only on Vista and later versions.    
**NOTE 2:** Application must be run with *Administrator* privileges, otherwise the function will fail to create symbolic link.   


* **hb_vfLoad( `<cFileName>, [ <nMaxSize> ]` ) *➜* cFileBody | NIL**        

* **hb_vfLock( `<pHandle>, <nStart>, <nLen>, [ <nType> ]` ) *➜* lOk**     

* **hb_vfLockTest( `<pHandle>, <nStart>, <nLen>, [ <nType> ]` ) *➜* nPID | 0 (nolock) | -1 (err)**

* **hb_vfMoveFile( `<cFileSrc>, <cFileDst>` ) *➜* nResult**   
    this function allows to **move** files between *different* file systems/drives
    and also *different* Harbour file *IO drivers*. This means
    that file name IO driver prefix is significant in both source and
    destination file names unless it's local FS operation.   
    When both file names point to the same Harbour file IO driver, 
    the function attempts to perform a simple rename operation. 
    If it fails then tries to copy the file to `<cFileDst>` and remove the source `<cFileSrc>`.    
    **Return value:** `0` on success, `-1` on failure. (Use FError() to determine the reason of failure)   
    <u>**NOTE:**</u> this is a new function, that's been added with [`2017-03-15 09:50 UTC+0100` commit](https://github.com/harbour/core/commit/06c1134d2c992b44101c05d6037bb1675baafa98) (it's **not** available on earlier versions).

* **hb_vfOpen( `[@]<cFileName>, [ <nModeAttr> ]` ) *➜* pHandle | NIL**    

* **hb_vfRead( `<pHandle>, @<cBuff>, [ <nToRead> ], [ <nTimeOut> ]` ) *➜* nRead**        

* **hb_vfReadAt( `<pHandle>, @<cBuff>, [ <nToRead> ], [ <nAtOffset> ]` ) *➜* nRead**        

* **hb_vfReadLen( `<pHandle>, <nToRead>, [ <nTimeOut> ]` ) *➜* cBuffer**       

* **hb_vfRename( `<cFileSrc>, <cFileDst>` ) *➜* nResult**        

* **hb_vfSeek( `<pHandle>, <nOffset>, [ <nWhence> ]` ) *➜* nOffset**        

* **hb_vfSize( `<pHandle> | <cFileName> [, <lUseDirEntry> ]` ) *➜* nSize**          

* **hb_vfTempFile( `@<cFileName>, [ <cDir> ], [ <cPrefix> ], [ <cExt> ], [ <nAttr> ]` ) *➜* pHandle> | NIL**   
creates temp file and stores the name of created file into (by ref) `cFileName`.

* **hb_vfTimeGet( `<cFileName>, @<tsDateTime>` ) *➜* lOk**      

* **hb_vfTimeSet( `<cFileName>, <tsDateTime>` ) *➜* lOk**         

* **hb_vfTrunc( `<pHandle>, [ <nAtOffset> ]` ) *➜* lOk**             

* **hb_vfUnlock( `<pHandle>, <nStart>, <nLen>` ) *➜* lOk**          

* **hb_vfWrite( `<pHandle>, <cBuff>, [ <nToWrite> ], [ <nTimeOut> ]` ) *➜* nWritten**      

* **hb_vfWriteAt( `<pHandle>, <cBuff>, [ <nToWrite> ], [ <nAtOffset> ]` ) *➜* nWritten**     


[**:back:  Home**](./Home)   