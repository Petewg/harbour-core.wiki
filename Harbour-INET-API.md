Back To [[APIs]]   

###Documentation for Harbour INET API


Syntax

* **hb_inetAccept( `<socket>` ) → SOCKET**   
Arguments:  `<socket>` An INET socket.   
Waits until a connection is available on a socket created with hb_inetServer(), returns a socket that can be used to communicate with the incoming client.
On error, NIL is returned and error code sets in the passed SOCKET.
This error can be accessed using hb_inetErrorCode() function.

* **hb_inetInit() -> lResult**         
   Returns .T. or .F. whether the internal INET system was successfully initialized
   Activate Harbour INET support; mainly used for winsock start up at the moment, but
      could be used in the future for many other purpose. Put it at the beginning
      of every program using INET functions.

* **hb_inetCleanup() -> NIL ?**        
   Terminate Harbour INET support; mainly used for Windows. Put it at the end of any program
      using Inet functions, just before the program exits.


* **hb_inetCreate( `[ <nTimeout> ]` ) -> SOCKET**          
   RETURNS An INET socket.
   `<nTimeout>` Socket timeout (optional) (what is the scale? seconds, milliseconds?)
   Create an INET socket, i.e. the raw data of the socket, that can be passed to a asynchronous
      connection function (hb_inetConnect() or hb_inetConnectIP()). This will prevent the
      connection function from allocating some data that could be never used in
      certain cases, i.e. an asynchronously detected timeout.

* **hb_inetClose( `<socket>` ) -> nResult**        
      Returns 0 on success or -1 on error; on error, the error code is set;
      (actually, on success the socket error code is set to 1 -- socket closed )
      <socket> a socket previously created  / opened
      Closes the socket, notifiying both ends of the communication pipe that the
      connection is over.
      If you have threads waiting for data to be read from
      this socket, this method will make them stop waiting and return an error
      (socket closed) to their callers.
      The method does not destroy the socket, which can be used by subordinate
      threads to check that the socket is closed, and so they should stop as soon
      as they can. Don't destroy the socket unless you are sure that no other
      thread is using it.

* **hb_inetFD( `<socket> [, <lNoSocket> ]` ) -> nResult**        
   `<socket>` a socket previously created  / opened. `<lNoSocket>` ?..
   

* **hb_inetstatus( `<socket>` ) -> nResult**             
   Get the status of a socket
   `<socket>` a socket previously created  / opened
    Returns 1 (one) if the socket exists, -1 if it does not

* **hb_inetErrorCode( `<socket>` ) -> nResult**                 
 Returns the last error code that has been provoked by a network operation,
   or 0 if none. `<socket>` a socket previously created  / opened
   Error codes are the ones used for winsock or UnixSockets (they are the same); 1 is reserved for 
   "connection closed" message.


* **hb_inetErrorDesc( `<socket>` ) -> cResult**            
   `<socket>` a socket previously created  / opened
    Returns System-dependant error string, describing the last error that occurred in the socket;
      the string is system dependent, and should be used only for debugging
      purposes.

* **hb_inetClearError( `<socket>` ) -> NIL ?**             
   Clear the socket error value. `<socket>` a socket previously created  / opened


* **hb_inetCount( `<socket>` ) -> nResult**            
   `<socket>` a socket previously created  / opened.
   Returns the amount of characters read or written in the latest socket operation.

* **hb_inetAddress( `<socket>` ) -> cServerAddress**      
   `<socket>` a socket previously created  / opened.
   Returns a string representing the remote server address in quad dot notation,
   e.g. `"192.168.1.1"`, or the local server address if the socket is server side.

* **hb_inetPort( `<socket>` ) -> cResult**              
   `<socket>` a socket previously created  / opened
   Returns the port name to which this socket is bound, or the remote port if this socket is connected with a remote host or client


* **hb_inetTimeout( `<socket> [, <nTimeout> ]` ) -> nPreviousTimeout**         
   `<socket>` a socket previously created  / opened.
   `<nTimeout>` is the new socket timeout value
   Get or sets/change the timeout value of a socket
   Returns the previous timeout value of the socket

* **hb_inetClearTimeout( `<socket>` )**          
   `<socket>` a socket previously created  / opened.
   Clears the default timeout of the given socket. Default timeout is used in all
      blocking operations.

* **hb_inetTimeLimit( `<socket> [, <nTimeLimit>]` ) -> NIL**             
  `<socket>` a socket previously created  / opened. `<nTimeLimit>` new time limit value to set.
   Sets or changes the time limit value of the socket. Returns the previous time limit value of the socket


* **hb_inetClearTimeLimit( `<socket>` ) -> NIL ?**                  
   `<socket>` a socket previously created  / opened. Clears the default time limit of the given socket.

* **hb_inetPeriodCallback( `<socket> [, <xCallback> ]` ) -> xPreviousCallback**              
   `<socket>` a socket previously created  / opened. `<xCallback>` is a new periodic callback
   Sets or gets the socket periodic callback value. RETURNS The previous periodic callback value.
   `xCallback` can be one of: a `codeblock, an `array` of (...), or a `(symbol)`. (Clarification needed...)

* **hb_inetClearPeriodCallback( `<socket>` )**                
   `<socket>` a socket previously created  / opened.  Clear the periodic callback value of a socket

* **hb_inetGetSndBufSize( `<socket>` ) -> nResult**            
   `<socket>` a socket previously created  / opened.  Returns the socket send buffer size or `-1` if the socket is closed or an error occurs.

* **hb_inetGetRcvBufSize( `<socket>` ) -> nResult**            
   `<socket>` a socket previously created  / opened.
   Returns the socket receive buffer size or `-1` if the socket is closed or an error occurs.

Back To [[APIs]]   