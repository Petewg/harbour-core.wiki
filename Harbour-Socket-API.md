[**:back:  Home**](./Home)   


### Harbour Socket API

###### *TODO: Add brief descriptions; few existing data have been found so far, although there are some info, scattered inside Changelog, that might be gleaned!*     **(Help is needed...)**
---

* **hb_socketAccept(`pSocket, [@aAddr], [nTimeout = FOREVER]`) *➜* hConnectionSocket**     

* **hb_socketAutoFlush(`<pSocket>, [<nTimeout>]`) *➜* nPrevTimeout**     
Enables or disables automatic flushing of written data.\
`<nTimeout>` is timeout for automatic flush operation on written data in milliseconds. `<nTimeout> = -1` means wait forever and
`<nTimeout> = 0` disables auto flush.\
Automatic flushing can help in adopting existing code anyhow it may strongly reduce the performance in some filters, i.e.
compression filters like ZSOCK have to add special data to the stream after each flush operation so it's suggested to call
flush explicitly when we want to force delivering written data to the peer.
         
* **hb_socketAutoShutdown(`pSocket, [lNewSetting]`) *➜* lPrevSetting**     
Enables or disables automatic shutdown, when connected socket is closed.

* **hb_socketBind(`<pSocket>, <aAddr>`) *➜* lSuccess**   
attempts to associate an address with an existing socket.   
arguments:   
   `<pSocket>`, a pointer to a socket that has been opened (created) using hb_socketOpen().
   `<aAddr>`,  array defining the address to be used. Structure of array is { nSOCKET_FAMILY, cADDRESS, nPORT }   
returns: True on success, false otherwise.   

* **hb_socketClose(`pSocket`) *➜* lSuccess**     

* **hb_socketConnect(`pSocket, aAddr, [nTimeout = FOREVER]`) *➜* lSuccess**     

* **hb_socketErrorString(`[nSocketErrror = hb_socketGetError()], [pSocket]`) *➜* cError**     

* **hb_socketFlush(`<pSocket>, [<nTimeout>], [<lSync>]`) *➜* nNotFlushedBytes**     
Flushes data written to socket.\
`<lSync>` parameter is logical value which can be used to force special synchronization method in some filters. Usually users 
do not have to use it in normal code.\
`<nTimeout>` defaults to 'FOREVER'.

* **hb_socketGetError() *➜* nSocketError**     

* **hb_socketGetFD(`pSocket`) *➜* nFD**     

* **hb_socketGetFilter(`<pSocket>`) *➜* cFilterName**    
Returns a filter name used by the `<pSocket>` socket.

* **hb_socketGetHostName(`aAddr`) *➜* cHostName**     

* **hb_socketGetHosts(`cAddr, [nFamily = HB_SOCKET_AF_INET]`) *➜* aHosts**     

* **hb_socketGetIFaces(`[nFamily], [lNoAliases]`) *➜* aIfaces**     

* **hb_socketGetOSError() *➜* nOSError**     

* **hb_socketGetPeerName(`pSocket`) *➜* aAddr | NIL**     

* **hb_socketGetRcvBufSize(`pSocket, @nValue`) *➜* lSuccess**     

* **hb_socketGetSndBufSize(`pSocket, @nValue`) *➜* lSuccess**     

* **hb_socketGetSockName(`pSocket`) *➜* aAddr | NIL**     

* **hb_socketListen(`<pSocket>, [<nQueueLen>]`) *➜* lSuccess**     
this function marks `<pSocket>` as a "passive socket", i.e. prepares the socket for incoming connections. It must be called so that the socket be able to accept connections.   
arguments:   
   `<pSocket>`, a pointer to a socket that has been opened (created) using hb_socketOpen().
   `<nQueueLen>`, optional number defining maximum pending connections that can be queued (if not specified, default is 10). Once a connection has been accepted, it is removed from queue, so the length of connection queue is not constant.   
returns: True on success, false otherwise.   

* **hb_socketOpen(`[nDomain = HB_SOCKET_AF_INET], [nType = HB_SOCKET_PT_STREAM], [nProtocol = 0]`) *➜* pSocket**     

* **hb_socketRead(`<pSocket>, @<cData>, [<nLen>], [<nTimeout>]`) *➜* nBytesRead**     
Reads from socket stream to `<cData>` (must be passed by reference). This function is similar to hb_socketRecv() but is always redirected to socket stream filters.\
`<nLen>` defaults to Len(cData), `<nTimeout>` defaults to 'FOREVER'.

* **hb_socketRecv(`pSocket, @cBuffer, [nLen = Len( cBuffer )], [nFlags = 0], [nTimeout = FOREVER]`) *➜* nBytesRecv**     

* **hb_socketRecvFrom(`pSocket, @cBuffer, [nLen = Len( cBuffer )], [nFlags = 0], @aAddr, [nTimeout = FOREVER]`) *➜* nBytesRecv**     

* **hb_socketResolveAddr(`cAddr, [nFamily = HB_SOCKET_AF_INET]`) *➜* cResolved**     

* **hb_socketResolveINetAddr(`cAddr, nPort`) *➜* aAddr | NIL**     

* **hb_socketSend(`pSocket, cBuffer, [nLen = Len( cBuffer )], [nFlags = 0], [nTimeout = FOREVER]`) *➜* nBytesSent**     

* **hb_socketSendTo(`pSocket, cBuffer, [nLen = Len( cBuffer )], [nFlags = 0], aAddr, [nTimeout = FOREVER]`) *➜* nBytesSent**     

* **hb_socketSetBlockingIO(`pSocket, lValue`) *➜* nSuccess**     

* **hb_socketSetExclusiveAddr(`pSocket, lValue`) *➜* lSuccess**     

* **hb_socketSetFilter(`<pSocket>, <cFilterName>, [hParams]`) *➜* pSocket | NIL**     
Adds or replaces socket filter(s).\
`<cFilterName>` is filter name. It's possible to set many filters in a single hb_socketSetFilter() call, separating filter names with `|` character, i.e.: `pSock := hb_socketSetFilter(pSocket, "ZSOCK|BFSOCK", hParams)`\
`<hParams>` is hash array with initialization parameters used by given socket filter. The core implementation recognize the following settings:\
  "readahead" -\> numeric value with size of read ahead buffer\
  "flush" -\> numeric value with auto flush parameter (for more information look at hb_socketAutoFlush())\
  "redir" -\> logical value which can be use to enable/disable hb_socketSend() and hb_socketRecv() redirection to filter stream.

* **hb_socketSetNoDelay(`pSocket, lValue`) *➜* lSuccess**     

* **hb_socketSetReuseAddr(`pSocket, lValue`) *➜* lSuccess**     

* **hb_socketSetKeepAlive(`pSocket, lValue`) *➜* lSuccess**     

* **hb_socketSetBroadcast(`pSocket, lValue`) *➜* lSuccess**     

* **hb_socketSetSndBufSize(`pSocket, nValue`) *➜* lSuccess**     

* **hb_socketSetRcvBufSize(`pSocket, nValue`) *➜* lSuccess**     

* **hb_socketSetMulticast(`pSocket, [nFamily = HB_SOCKET_AF_INET], cAddr`) *➜* lSuccess**     

* **hb_socketSelectRead(`pSocket, [nTimeout = FOREVER]`) *➜* nRet**     

* **hb_socketSelectWrite(`pSocket, [nTimeout = FOREVER]`) *➜* nRet**     
* **hb_socketSelectWriteEx(`pSocket, [nTimeout = FOREVER]`) *➜* nRet**     

* **hb_socketSelect(`aRead, lSetRead, aWrite, lSetWrite, aExcep, lSetExcep, [nTimeout = FOREVER]`) *➜* nRet**     

* **hb_socketShutdown(`pSocket, [nMode = HB_SOCKET_SHUT_RDWR]`) *➜* lSuccess**     

* **hb_socketWrite(`<pSocket>, <cData>, [<nLen>], [<nTimeout>]`) *➜* nBytesWritten**     
Writes `<cData>` to socket stream. This function is similar to hb_socketSend() but it is always 
redirected to socket stream filters. Written data is not flushed by default and it should be flushed explicitly 
by hb_socketFlush(). Automatic flushing can be enabled by hb_socketAutoFlush() function.\
`<nLen>` defaults to Len(cData), `<nTimeout>` defaults to 'FOREVER'.


---
   * See also [this interesting post about sockets](https://stackoverflow.com/a/27017691)   

---
[**:back:  Home**](./Home)   