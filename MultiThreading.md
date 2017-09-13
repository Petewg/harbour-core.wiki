:back: **[[Home]]**

### [Multiple Threads and Mutexes](https://github.com/harbour/core/blob/master/src/vm/thread.c)
*For a quite detailed reference about Harbour multi thread programming, see* <u>[Alexander Kresin 's pages.](http://www.kresin.ru/en/hrbfaq_3.html#Doc11)</u> *Also refer to* <u>[Harbour/doc/xhb-diff.txt](https://raw.githubusercontent.com/harbour/core/master/doc/xhb-diff.txt)</u>  *(scroll down to reach* MULTI THREAD SUPPORT *section)*.       

* **hb_threadStart(`[<nThreadAttrs>,] <@sStart()>|<bStart>|<cStart> [, <params,...>]` ) *➜* pThreadID|NIL**     
attempts to create a new thread and start executing the code specified by `<@sStart()>|<bStart>|<cStart>` which can be a function Symbol or a code-Block or a function Name. `<params,...>` is an optional list of parameters passed to the function or code-block. `[<nThreadAttrs>]`, if passed, specifies the attributes of thread, as defined into *hbthread.ch*   
Returns either a `pointer` to the newly created thread or `NIL` on failure. 

* **hb_threadSelf() *➜* pThreadID> | NIL**  
returns either the `pointer` of thread, from inside which, this function is invoked or `NIL` if this pointer happens to be NULL. 

* **hb_threadID(`[<pThreadID>]`) *➜* nThreadNo**        
returns the numeric ID of the the current or `<pThreadID>` thread into the threads' stack. 

* **hb_threadIsMain(`[<pThID>]`) *➜* lMainHvmThread**   
it returns true if the given `[<pThID>]` thread ID or the current thread (if no ID is given) is main HVM thread.   
(*note: this is a new function added on 2017-07-27 with [this commit](https://github.com/harbour/core/commit/9eccf9414ace31bffec9b22bea90f129b2b3d14e), therefore not available in earlier builds).*

* **hb_threadJoin(`<pThreadID> [, @<xRetCode>]`) *➜* lOK**    
suspends execution of the current thread, until the thread pointed by `<pThreadID>` ends executing (exit). If `@<xRetCode>` passed (by reference), obtains the exit (?) code of the joined thread.

* **hb_threadDetach(`<pThreadID>`) *➜* lOK**        
detaches (disconnects) the `<pThreadID>` thread from current process, leaving it running separately. Detached thread will release all of its resources automatically upon ending running.

* **hb_threadQuitRequest(`<pThreadID>`) *➜* lOK**      
sends a QUIT request to given `<pThreadID>` (child) thread, while suspends the execution of current (sender) thread, waiting for the implementation of request (that is, the termination of `<pThreadID>` thread).

* **hb_threadTerminateAll() *➜* NIL**      
sends to all threads a request to complete (terminate) their running and waits until it happens. It can be called only from the main thread. 

* **hb_threadWaitForAll() *➜* NIL**     
waits until all the threads have finished running. 

* **hb_threadWait(`<pThreadID>|<apThreadID>, [<nTimeOut>] [, <lAll>]`) *➜* `nThreadNo | nThreadCount | 0`**     
suspends execution of the current thread for `<nTimeOut>` seconds (or forever, if no time-out specified), waiting for the completion of either the `<pThreadID>` thread, or `one` of the threads in the array of pointers `<apThreadID>`, or `all` the threads of that array when `<lAll>` passed as `.T.`.   
Returns the `ID` number of the thread completed, or the total number of the threads completed in the given period (if `<lAll>`==.T.), or `0` (zero) if none of the requested thread(s) has been completed and the time-out has elapsed.

* **hb_threadOnce(`@<onceControl> [, <bAction>|<@sAction()>]` ) *➜* lFirstCall**   

* **hb_threadOnceInit(`@<item>, <value>`) *➜* lInitialized**       

* **__vmCountThreads(`[@<nStacks>], [@<nThreads>]`) *➜* nThreads**     
returns the number of active threads.

---

* **hb_mutexCreate() *➜* pMutex**       
creates [<u><strong>a mutex</strong></u>](http://stackoverflow.com/a/34558) and returns its handle (pointer).    
In general, a *mutex* is a kind of a *flag* visible and respected by all running threads. It is used by a thread (which can hold the mutex by locking it) to "inform" the other threads, that it is entering into a critical stage during which it will use and probably alter(!) some shared resources (usually variables with application-wide scope) and because of this, they do not permitted accessing/utilizing of those resources; therefore, they have to wait until the mutex be unlocked. This mechanism prevents the so called ["race conditions"](http://stackoverflow.com/questions/34510/what-is-a-race-condition) that may happen in a multi-threading application.

* **hb_mutexLock(`<pMutex> [, <nTimeOut>]`) *➜* lLocked**      
locks the `<pMutex>` for the thread that invokes the lock. Practically this means that the thread will have exclusive access of any shared resource contained in the code following the mutex-locking, until either explicitly unlocks the mutex (by 'hb_mutexUnlock()')  or the `<nTimeOut>` (in milliseconds) elapsed.    
Returns .T. on successful locking, .F. otherwise.

* **hb_mutexUnlock(`<pMutex>`) *➜* lOK**       
unlocks a previously locked mutex. Returns .T. on successful unlocking, .F. otherwise.

* **hb_mutexNotify(`<pMutex> [, <xVal>]`) *➜* NIL**        

* **hb_mutexNotifyAll(`<pMutex> [, <xVal>]`) *➜* NIL**        

* **hb_mutexSubscribe(`<pMutex>, [<nTimeOut>] [, @<xSubscribed>]` ) *➜* lSubscribed**        

* **hb_mutexSubscribeNow(`<pMutex>, [<nTimeOut>] [, @<xSubscribed>]`) *➜* lSubscribed**      

* **hb_mutexEval(`<pMutex>, <bCode>|<@sFunc()> [, <params,...>]` ) *➜* xCodeResult**       

* **hb_mutexExists( `<pMutex>` ) *➜* lExists**   
it returns true if the given `<pMutex>` parameter is pointer item to a fully functional mutex.   
(*note: this is a new function added on 2017-07-27 with [this commit](https://github.com/harbour/core/commit/9eccf9414ace31bffec9b22bea90f129b2b3d14e), therefore not available in earlier builds).*

* **hb_mutexQueueInfo(`<pMutex>, [ @<nWaitersCount>] [, @<nQueueLength>]`) *➜* .T.**      

* **hb_mtvm() *➜* lMultiThreadVM**  
checks if the application is multi-thread ready, which, by the way, can be enabled by compiling the application with `-mt` Harbour switch.



:back: **[[Home]]**