[**:back:  Home**](./Home)   


### Harbour Socket API

(TODO: Add brief descriptions; - *very few (read: nothing) existing data have been found so far, although there are some info scattered inside Changelog that might be gleaned!* - (**help is needed...**)

* **hb_socketGetError() *➜* nSocketError**     

* **hb_socketGetOSError() *➜* nOSError**     

* **hb_socketErrorString(`[nSocketErrror = hb_socketGetError()], [hSocket]`) *➜* cError**     

* **hb_socketGetSockName(`hSocket`) *➜* aAddr | NIL**     

* **hb_socketGetPeerName(`hSocket`) *➜* aAddr | NIL**     

* **hb_socketOpen(`[nDomain = HB_SOCKET_AF_INET], [nType = HB_SOCKET_PT_STREAM], [nProtocol = 0]`) *➜* hSocket**     

* **hb_socketClose(`hSocket`) *➜* lSuccess**     

* **hb_socketShutdown(`hSocket, [nMode = HB_SOCKET_SHUT_RDWR]`) *➜* lSuccess**     

* **hb_socketBind(`hSocket, aAddr`) *➜* lSuccess**     

* **hb_socketListen(`hSocket, [iQueueLen = 10]`) *➜* lSuccess**     

* **hb_socketAccept(`hSocket, [@aAddr], [nTimeout = FOREVER]`) *➜* hConnectionSocket**     

* **hb_socketConnect(`hSocket, aAddr, [nTimeout = FOREVER]`) *➜* lSuccess**     

* **hb_socketSend(`hSocket, cBuffer, [nLen = Len( cBuffer )], [nFlags = 0], [nTimeout = FOREVER]`) *➜* nBytesSent**     

* **hb_socketSendTo(`hSocket, cBuffer, [nLen = Len( cBuffer )], [nFlags = 0], aAddr, [nTimeout = FOREVER]`) *➜* nBytesSent**     

* **hb_socketRecv(`hSocket, @cBuffer, [nLen = Len( cBuffer )], [nFlags = 0], [nTimeout = FOREVER]`) *➜* nBytesRecv**     

* **hb_socketRecvFrom(`hSocket, @cBuffer, [nLen = Len( cBuffer )], [nFlags = 0], @aAddr, [nTimeout = FOREVER]`) *➜* nBytesRecv**     

* **hb_socketSetBlockingIO(`hSocket, lValue`) *➜* nSuccess**     

* **hb_socketSetNoDelay(`hSocket, lValue`) *➜* lSuccess**     

* **hb_socketSetExclusiveAddr(`hSocket, lValue`) *➜* lSuccess**     

* **hb_socketSetReuseAddr(`hSocket, lValue`) *➜* lSuccess**     

* **hb_socketSetKeepAlive(`hSocket, lValue`) *➜* lSuccess**     

* **hb_socketSetBroadcast(`hSocket, lValue`) *➜* lSuccess**     

* **hb_socketSetSndBufSize(`hSocket, nValue`) *➜* lSuccess**     

* **hb_socketSetRcvBufSize(`hSocket, nValue`) *➜* lSuccess**     

* **hb_socketGetSndBufSize(`hSocket, @nValue`) *➜* lSuccess**     

* **hb_socketGetRcvBufSize(`hSocket, @nValue`) *➜* lSuccess**     

* **hb_socketSetMulticast(`hSocket, [nFamily = HB_SOCKET_AF_INET], cAddr`) *➜* lSuccess**     

* **hb_socketSelectRead(`hSocket, [nTimeout = FOREVER]`) *➜* nRet**     

* **hb_socketSelectWrite(`hSocket, [nTimeout = FOREVER]`) *➜* nRet**     

* **hb_socketSelectWriteEx(`hSocket, [nTimeout = FOREVER]`) *➜* nRet**     

* **hb_socketSelect(`aRead, lSetRead, aWrite, lSetWrite, aExcep, lSetExcep, [nTimeout = FOREVER]`) *➜* nRet**     

* **hb_socketResolveINetAddr(`cAddr, nPort`) *➜* aAddr | NIL**     

* **hb_socketResolveAddr(`cAddr, [nFamily = HB_SOCKET_AF_INET]`) *➜* cResolved**     

* **hb_socketGetHostName(`aAddr`) *➜* cHostName**     

* **hb_socketGetHosts(`cAddr, [nFamily = HB_SOCKET_AF_INET]`) *➜* aHosts**     

* **hb_socketGetIFaces(`[nFamily], [lNoAliases]`) *➜* aIfaces**     

* **hb_socketGetFD(`hSocket`) *➜* nFD**     

* **hb_socketSetFilter(`hSocket, cFilterName, [hSockParams]`) *➜* hSocket**     

* **hb_socketGetFilter(`hSocket`) *➜* cFilterName**     

* **hb_socketRead(`hSocket, @cBuffer, [nLen = Len( cBuffer )], [nTimeout = FOREVER]`) *➜* nBytesRead**     

* **hb_socketWrite(`hSocket, cBuffer, [nLen = Len( cBuffer )], [nTimeout = FOREVER]`) *➜* nBytesWritten**     

* **hb_socketFlush(`hSocket, [nTimeout = FOREVER], [lSync]`) *➜* nBytesLeft**     

* **hb_socketAutoFlush(`hSocket, [nNewSetting]`) *➜* nPrevSetting**     

* **hb_socketAutoShutdown(`hSocket, [lNewSetting]`) *➜* lPrevSetting**     

---
   * See also [this interesting post about sockets](https://stackoverflow.com/questions/27014955/socket-connect-vs-bind)   

---
[**:back:  Home**](./Home)   