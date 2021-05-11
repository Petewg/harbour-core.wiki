# hbcURL Library Functions
\- This is a synoptic presentation of [___"curl_easy\_...()"___](https://curl.se/libcurl/c/libcurl-easy.html) family of functions. The word "easy" in their names, creates a sense of easiness, which is probably true for a C developer's standards of easiness but not quite true for an xBase developer. In fact, these functions, just like any other piece of software, without some, even rudimentary, documentation, are not so "easy to use". So, here it is some of  brief notes, which could hopefully make things a bit easier, for ordinary users of Harbour.    
#

### [**curl_global_init( nFlags )**](https://curl.se/libcurl/c/curl_global_init.html) ➜ nError   
- This function sets up the program environment needed by libcurl library and must be called __before__ any other libcurl function. 
A returned value other than zero is not good news, since it usually means that "something went wrong and you cannot use the other cURL functions". 

### [**curl_global_cleanup()**](https://curl.se/libcurl/c/curl_global_cleanup.html) ➜ NIL   
- This function releases resources acquired by curl_global_init(). Practically it should be invoked __once__ "..after you are done using libcurl", f.e., at the end of program execution. 


### [**curl_easy_init()**](https://curl.se/libcurl/c/curl_easy_init.html) ➜ hCurl   
- This function creates a __curl handle__ that will be used in all subsequent operations. Normally, it's the first function to be called (more precisely, just after the `curl_global_init()` function).   
- Example usage: 
   ```Harbour
         hCurl := curl_easy_init()
   ```

### [**curl_easy_cleanup( hCurl )**](https://curl.se/libcurl/c/curl_easy_cleanup.html) ➜ NIL
- This is the last function that must be called for an easy session. `hCurl` is the handle that has been returned by a previous `curl_easy_init()` call.
_Don't call this function if you intend to transfer more files, __re-using handles__ is a key to good performance with libcurl._

### [**curl_easy_dl_buff_get( hCurl )**](./hbCurl.md#curl_easy_dl_buff_get) ➜ cBuffer
- This function is a __harbour extension!__ Returns the download buffer, after such a _downloading relevant_ operation has successfully been completed. 
- Example usage: 
   ```Harbour
         cBuffer := curl_easy_dl_buff_get( hCurl )
         hb_MemoWrit( cFileName, cBuffer )
   ```
### [**curl_easy_duplicate( hCurl )**](https://curl.se/libcurl/c/curl_easy_duphandle.html) ➜ hNewCurl
- Duplicates the passed `hCurl` with all its options. the newly created `hNewCurl` handle must explicitly be freed with `curl_easy_cleanup()` function. 