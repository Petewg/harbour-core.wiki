[[Home]]    

* **hb_idleAdd(`<bAction>`) -> nHandle**     
adds a new background task and return its handle. `<bAction>` is the code-block being executed during each idle state.

* **hb_idleDel(`<nHandle>`) -> bAction**        
deletes a background task with given `<nHandle>` and returns the code-block associated to this task.

* **hb_idleReset() -> NIL**  
it's called from user code to reset idle state.


* **hb_idleSleep(`<nMillisecs>`) -> NIL**       
put program execution in idle state for given `<nMillisecs>` period, expressed in milliseconds.

* **hb_idleState() -> NIL**          
signal that the user code is in idle state which practically means, evaluates a single background task and calls the garbage collector.

* **hb_IsArray(`<xExp>`) -> lResult**     
determines if `<xExp>` evaluates to an array value (type A).

* **hb_IsBlock(`<xExp>`) -> lResult**          
determines if `<xExp>` evaluates to a code-block (type B).

* **hb_IsChar(`<xExp>`) -> lResult**    
determines if `<xExp>` evaluates to a character value including both strings (type C) and memo (type M) values.

* **hb_IsDate(`<xExp>`) -> <lResult**    
determines if `<xExp>` evaluates to date value (type D).

* **hb_IsDateTime(`<xExp>`) -> lResult**    
determines if `<xExp>` evaluates to a timestamp (type T) or a date (type D) value.

* **hb_IsEvalItem(`<xExp>`) -> lResult**    
determines if `<xExp>` can be evaluated with the Eval() function (f.e. returns .T. for code-blocks and symbols) (types B and S).

* **hb_IsFunction(`<cFunctionName>`) -> lResult**    
returns .T. if the symbol `<cFunctionName>` has a function/procedure pointer; can be used, f.e., to check if a given `<cFunctionName>` function has been linked within executable.

* **hb_IsHash(`<xExp>`) -> lResult**          
determines if `<xExp>` evaluates to a hash value (type H).

* **hb_IsHashKey(`<xExp>`) -> lResult>**     
determines if `<xExp>` can be used as a hash key (types N, D, T, C and P).

* **hb_IsLogical(`<xExp>`) -> lResult**          
determines if `<xExp>` evaluates to a logical value (type L).

* **hb_IsMemo(`<xExp>`) -> lResult**          
determines if `<xExp>` evaluates to a memo value (type M).

* **hb_IsNIL(`xExp`) -> lResult**          
determines if `<xExp>` evaluates to NIL (type U).

* **hb_IsNull(`<xExp>`) -> lResult**          
determines if the length of `<xExp>`, when is a string, an array or a hash, is zero ( Len() == 0 ).

* **hb_IsNumeric(`<xExp>`) -> lResult**          
determines if `<xExp>` evaluates to a numerical value (type N) (applicable for both integers and floating point numbers).

* **hb_IsObject(`<xExp>`) -> lResult**          
determines if `<xExp>` evaluates to an object value (type O).

* **hb_IsPointer(`<xExp>`) -> lResult**          
determines if `<xExp>` evaluates to pointer value (type P).

* **hb_IsPrinter(`[<cPrinter>]`) -> lExists**     
returns .T. if `<cPrinter>` can be used for printing operations. If no `<cPrinter>` passed, `LPT1` is assumed (default).

* **hb_IsProcess(`<cExeFile>`) -> lBoolean**   
returns .T. if `cExeFile` is running.

* **hb_IsString(`<xExp>`) -> lResult**          
determines if `<xExp>` evaluates to string value (type C). NOTE: It will return .F. with memo values (type M).

* **hb_IsSymbol(`<xExp>`) -> lResult**          
determines if `<xExp>` evaluates to a symbol value (type S).

* **hb_IsTimestamp(`<xExp>`) -> lResult**          
determines if `<xExp>` evaluates to a timestamp (type T).

[[Home]]    