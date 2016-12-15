Back To [[APIs]]

* **win_bitmapIsSupported(`<hDC>, <cBMPbuffer>`) -> nRetval**    
    returns `0` if supported, `< 0` otherwise.

* **win_bitmapType(`<cBMPbuffer>`) -> nType**      
    returned values: `1=BMP, 2=JPEG, 3=PNG, 0=UNKNOWN`.

* **win_DrawBitmap(`<hDC>, <cBMPbuffer>, nLeft, nTop, nRight, nBottom, nWidth, nHeight`) -> lSuccess**   
   *(further documentation/syntax verification(?) is needed..)*

* **win_GetCommandLineParam() -> cParams**   
returns a string with command line parameters that have been passed upon program startup or empty string if no params passed.

* **win_GetOpenFileName(`[[@]<nFlags>], [<cTitle>], [<cInitDir>], [<cDefExt>], [<acFilter>], [[@]<nFilterIndex>], [<nBufferSize>], [<cDefName>]`) -> cFilePath | cPath + e"\0" + cFile1 [ + e"\0" + cFileN ] | ""**    
opening file dialog, returns *cFullPathFilename* if only one file selected, or a <u>**cList**</u> of items delimited by a null char `Chr(0)` containing the FilePath (first item) and the filenames (following items without path), if more than one file selected, or *empty* string if no file selected (e.g. when dialog canceled by user).

* **win_GetSaveFileName(`[[@]<nFlags>], [<cTitle>], [<cInitDir>], [<cDefExt>], [<acFilter>], [[@]<nFilterIndex>], [<nBufferSize>], [<cDefName>]`) -> cFilePath | cPath + e"\0" + <cFile1> [ + e"\0" + cFileN ] | ""**    
saving file dialog, returns same value(s) as the above *win_GetOpenFileName()* function.

* **win_LoadBitmapFile(`<cBMPFile>`) -> cBMPbuffer**    
* **win_LoadResource(` [<cResourceName>]|[, <cResourceType>]`) -> hResourceHanle**      

* **win_N2P(`<nNum>`) -> pPointer**    
converts an unsigned numeric value to a value of type pointer.

* **win_P2N(`<pPointer>`) -> nNum**      
converts a value of type pointer to unsigned numeric value.

* **win_osIsVistaOrUpper() -> .T. | .F.**   
   check if windows version is **Vista** or a later (higher) version.
* **win_osIsWinXPOrUpper()  -> .T. | .F.**     
   check if windows version is **XP** or a later version
* **win_osIsXP()  -> .T. | .F.**     
   check if windows version is **XP** (*but no lower/higher*).

* **win_osVersionInfo() -> aInfo**     
returns array with version info elements: `{ nMajorVersion, nMinorVersion, nBuildNumber, nPlatformId, cServicePack}`. 
for more see [OSVERSIONINFO @ msdn](https://msdn.microsoft.com/en-us/library/windows/desktop/ms724834(v=vs.85).aspx) 

* **win_PrintDataRaw(`<cPrinter>, <cData> [,<cDocName>]`) -> nBytesPrinted**    
 It's similar to 'win_PrintFileRaw()' but sends to given printer passed in 2-nd parameter `<cData>` instead of file body. On error it returns negative value.

* **win_PrintDlgDC(`[@<cDevice>],[<nFromPage>],[<nToPage>],[<nCopies>]`)-> hDC**   

* **win_printerExists(`<cPrinterName>`) -> lExists**    
checks if `cPrinterName` printer is present. Won't check (i.e. returns .F.) legacy device names like `"LPTn[:]"`, `"COMn[:]"`.

* **win_printerGetDefault() -> cDefaultPrinterName**    
returns the name of the default printer for the current user on the local computer.  

* **win_printerList(`[lPrinterNamesOnly] [, lLocalPrintersOnly]`) -> aPrinterList**    
returns 1-dim array with PrinterNames if 1st par==.F., or array of array(s) for each printer 
with struct: `{ "PrinterName", "Port", "Type"(LOCAL/NETWORK), "DriverName", "ShareName", "ServerName" }`
NOTE: "Type" value is not always accurate. f.e.: network printer connected to ip-port is referred as LOCAL.

* **win_printerPortToName(`<cPort>`) -> cPrinterName**   
returns the name of printer connected to `cPort`. empty string will be returned if no printer 
is connected or on error. `cPort` can be a plain port name such as `"LPT1:"`, `"USB001"` or ip address 
like `"192.168.1.50"` et.c.

* **win_printerSetDefault(`<cPrinterName>`) -> lSuccess**     
sets `cPrinterName` as default printer.

* **win_printerStatus(`[<cPrinterName>]`) -> nStatus**    
returns status of `cPrinterName` printer, or status of default printer if no `cPrinterName` specified.
`nStatus==0` means no error (?), any other value denotes some kind of error; evidently, wrong/invalid printer names will return error (`-1`).

* **win_PrintFileRaw(`<cPrinterName>, <cFileName>`) -> nBytesWritten**    
sends contents of file `cFileName` to printer `cPrinterName`. 
Returns number of bytes printed or negative value on error.

* **win_ShellNotifyIcon(`[<hWnd>], [<nUID>], [<nMessage>], [<hIcon>], [<cTooltip>], [<lAddDel>]`) -> lOK**    

* **win_SysRefresh(`<nMilisecs>`) -> 0**     
Forces system events processing which may means that it "dispatches incoming sent messages, checks the thread message queue for a posted message, and retrieves the message (if any exist)" (MS). Can (must?) be used/invoked inside heavy processing loops to avoid the application stops responding. (That's the best I did conclude from its sources :-) any better documentation is welcome)

* **win_Unicode() -> .T.|.F.**   
checks if UNICODE encoding is in use or not.

-----------      

* **wapi_CreateDC(`[<cDriver>], [<cDeviceName>], [<cOUtput>], <pDeviceMode>`) -> hDC**   

* **wapi_FindWindow(`[cClassName], [cWindowName]`) -> hWnd**    
 returns a handle to the top-level window whose window name (i.e. title) match the `cWindowName`.   
<u><em>**IMPORTANT NOTE:**</em></u> The `hWnd` returned by this function is actually a pointer (valtype==`P`).   
Use `win_P2N( hWnd )`, if needed, to convert it to a usable (numeric) handler. The same apply for all the hbwin functions that return a `hWnd`.


* **wapi_GetACP() -> nCodePage**    
* **wapi_GetActiveWindow() -> hWnd**      

* **wapi_GetLastError() -> nErrorCode**      
returns the calling thread's last-error code value. 
 As stated [by MS](https://msdn.microsoft.com/en-us/library/windows/desktop/ms679360(v=vs.85).aspx) "The last-error code is maintained on a per-thread basis. Multiple threads do not overwrite each other's last-error code." 
<a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms679360(v=vs.85).aspx" target="_blank">MS-site</a>
* **wapi_SetLastError(`<nErrorCode>`) -> NIL**   
Sets the last-error code for the calling thread.

* **wapi_GetLongPathName( `<cShortPath>, [@cLongPath] [, nLengthLimit]` ) -> nLongLength**      
   Converts the specified `<cShortPath>` path to its long form.   
   
* **wapi_GetShortPathName( `<cLongPath>, [@cShortPath] [, nLengthLimit]` ) -> nShortLenght**     
   Retrieves the short path form of the specified `<cLongPath>` path.

* **wapi_GetOEMCP() -> nOEMCodePage**   

* **wapi_GetSystemDirectory() -> cSystemDirectoryFullPath**     
retrieves the path of the system directory (f.e. *C:\Windows\system32*)

* **wapi_GetVolumeInformation(`<cRootPath>, @<cVolumeName>, @<nSerial>, @<nMaxComponentLength>, @<nFileSystemFlags>, @<cFileSystemName>`) -> lSuccess**    
stores volume informations to (by ref) params.

* **wapi_GetWindowsDirectory() -> cWindowsDirectoryFullPath**    
retrieves the path of the windows directory (f.e. *C:\Windows*)

* **wapi_IsIconic(`<hWnd>`) -> .T.|.F.**      

* **wapi_IsUserAnAdmin() -> .T.|.F.**    

* **wapi_IsWindow(`<hWnd>`) -> .T.|.F.**     

* **wapi_IsZoomed(`<hWnd>`) -> .T.|.F.**     

* **wapi_LoadImage(`[<hInstance>], <cName>, [<nType>], [<nWidth>], [<nHeight>], [<nFlags>]`) -> hImage**   

* **wapi_MessageBeep(`<nType>`) -> lOk**   
Plays a waveform sound of a certain type. refer to `hbwin.ch` for nTypes.

* **wapi_MessageBox(`[<hWnd>], [<cMessageText>], [<cCaption>], [<nType>]`) -> nButtonClicked**    
returns the **constant** integer value, assigned to button clicked.
NOTE:  this value is not the positional number of the button (as is f.e in Alert() function).   
--[refer to MSDN](https://msdn.microsoft.com/en-us/library/windows/desktop/ms645505(v=vs.85).aspx) for more. 
Also, refer to `hbwin.ch` for supported nTypes. 


* **wapi_SetFocus(`<hWnd>`) -> prevhWnd**  
Sets the keyboard focus to the specified window. Returns the handle to the window that 
previously had the keyboard focus. If the `hWnd` parameter is invalid or the window is not attached 
to the calling thread's message queue, the return value is NULL.

* **wapi_ShellExecute(`[<hWnd>], [<cOperation>], [<cFile>], [<cParameters>], [<cWorkDirectory>], [<nShowCmd>]`) -> nResult**    
(shell) performs the `cOperation` on `cFile`. `cParameters` are optional parameters that are passed to operation.   
Returns a value `>=32` on success, or `<32` on failure.    
Possible values for `<cOperation>` is 'edit', 'explore', 'open', 'print', 'play(?)', 'properties(?)'.   
See complete documentation of [ShellExecute at MSDN](https://msdn.microsoft.com/en-us/library/windows/desktop/bb762153(v=vs.85).aspx)


* **wapi_Sleep(`<nMilliseconds>`) -> NIL**    
suspends the execution of the current thread until the time-out interval <nMilliseconds> elapses.



Back To [[Contribs]]