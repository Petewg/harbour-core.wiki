:back: **[[Home]]**

### Dynamic symbol table management

Harbour maintains a dynamic symbol table which can store up to **65535** symbols.
Each *non-static* **function, object message, alias, field, private and public** name 
allocates one item in symbol table. _The same names share one symbol._   
Below, are the available functions that help exporting several info, regarding the dynamic symbol table.   

* **__dynsCount()*➜* nSymbols**     
How much symbols have been already allocated/stored in dynamic symbol table? 

* **__dynsGetIndex( `<cSymbol>` ) *➜* ndsIndex**     
returns the ordinal index number of the given `<cSymbol>` into symbol table.

* **__dynsGetName( `ndsIndex` ) *➜* cName**     
returns the name of symbol found in `ndsIndex` position of symbol table.

* **__dynsIsFun( `<cSymbol> | <ndsIndex>`) *➜* TRUE|FALSE**     
returns `.T.` if the given `<cSymbol>` (or the symbol in `<ndsIndex>` position) has a function/procedure pointer. In other words the returned value will be either: `TRUE` if `<cSymbol>` is a function/procedure or `FALSE` if it's a variable, alias etc.

* **__dynsGetPRF( `<ndsIndex>` ) *➜* aInfo**     
*profiling function:* It returns an array with two items `{ nCalls, nTime }` where:   
`nCalls` item represents the number of  times the function or procedure, found in `<ndsIndex>` position of symbol table, has been called   
`nTime` item represents the total time that has been consumed in executing that function/procedure.   
  - <u>**NOTES:**</u>
     - ```__SetProfiler( .T. ) ``` must have been invoked prior to calling this function, otherwise values of both items will be zero!   
     - In order to use the Harbour Profiler, Harbour itself must have been built using **HB_USE_PROFILER**, since profiler code (in HVM) is disabled, by default.

* **__dynsN2Ptr( `<cSymbol>` ) *➜* pSymbol**     
name to pointer conversion. (valtype: `P`)

* **__dynsN2Sym( cSymbol ) *➜* sSymbol**     
name to symbol conversion. (valtype: `S`)

* **__dynsP2Name( pSymbol ) *➜* cName**     
pointer to name conversion. (valtype: `C`)

* **__dynsVerify() *➜* nResult**     
internal function used to debug dynamic symbol integrity. Returns `0`=Ok, `< 0`=Problem?

* **__SetProfiler( .T.|.F. )**   
turns the profiler mechanism ON or OFF. Used along with `__dynsGetPRF()` to allow gathering symbol usage data.   

<hr width="100%" background-color="red" size=2>

[In a message in Harbour users group](https://groups.google.com/forum/#!msg/harbour-users/Vv1cWVqwhtE/OuQo6IxxBQAJ), Przemek wrote the bellow comment and code regarding the size of dynamic symbol table:
> In normal applications 65535 is reasonable limit,   
any how if someone wants to exploit it then it can always    
do that regardless of the limit, i.e. using code like:

```Harbour
   PROCEDURE main()
      LOCAL i := 0, v
      WHILE .T.
         v := "var" + LTrim( str( ++i ) )
         PRIVATE &v
      ENDDO
   RETURN 
```
<hr width="100%" background-color="red" size=2>

### MemVar (public & private memory variables) handling
*Note: all the functions below, do work with public and/or private variables only; they are literally "blind" to other type of variables, like LOCALs, STATICs et.c., thereby they can't and won't operate with such variables.*\
*Worth noting that in Harbour Reference Guide there is <u>quite a good documentation</u> for these functions you can read about, starting from [**:point_right: here**](https://harbour.github.io/doc/harbour.html#__mvclear), (just ignore a few inaccuracies that ensued due to source-code changes made during years of development).* 

* **__mvPublic(`<cVarName>, [<cVarNameN>], [{"cVar1","cVar2", ...}]`) *➜* NIL**     
attempts to create one or more *PUBLIC* variable(s) with name(s) passed; note that besides of single var names, an one-dimensional array, filled with (valid) variable names, can be used, also.

* **__mvPrivate(`<cVarName>, [<cVarNameN>], [{"cVar1","cVar2", ...}]`) *➜* NIL**     
same as public vars creation (see above) but used for private vars creation.

* **__mvScope(`<cVarName>`) *➜* nScope**   
returns the functional scope (operative range, i.e. visibility and accessibility level) of a variable, public or private.\
Scope constants, returned by this function, are defined in [hbmemvar.ch](https://raw.githubusercontent.com/harbour/core/master/include/hbmemvar.ch); for reader's convenience, they are shown in the table below:

   identifier|constant value|meaning/description
   ----------|:--------------:|-------
   HB_MV_NOT_FOUND     |   -2 | not found in the symbols table
   HB_MV_UNKNOWN       |   -1 | not created yet
   HB_MV_ERROR         |    0 | information cannot be obtained
   HB_MV_PUBLIC        |    1 | PUBLIC variable
   HB_MV_PRIVATE_GLOBAL|    2 | PRIVATE <b>[*]</b> created outside of current function/procedure
   HB_MV_PRIVATE_LOCAL |    4 | PRIVATE <b>[**]</b> created in current function/procedure 
   HB_MV_PRIVATE       |    6 | PRIVATE <b>[**]</b> variable 

   *<b>[\*]</b> Practically, any value equal to or greater than `2`, may consider denoting a PRIVATE.*\
   *<b>[\*\*]</b> In my tests for privates vars, I didn't see any other value except `2`, regardless of their creation area, that is, inside or outside of testing function/procedure; perhaps the use of those #defines (4,6) was planned, yet never implemented?*

* **__mvClear() *➜* NIL**     
this function clean-ups working memory, by *destroying* every memory variable visible. (*see more at [__mvClear()](https://harbour.github.io/doc/harbour.html#__mvclear) entry, in Harbour Reference Guide*).

* **__mvDbgInfo(`<nScope> [,nPosition [,@cVarName]]`) *➜* xValue**	   
retrieves informations about memvar variables. (*see more at [__mvDbgInfo()](https://harbour.github.io/doc/harbour.html#__mvdbginfo) entry, in Harbour Reference Guide*).

* **__mvExist(`<cVarName>`)  *➜* lExists**     
returns `.T.` if exists a public or private variable with name `cVarName`, otherwise `.F.`


* **__mvGet(`<cVarName>`) *➜* xValue**   
if the given (public or private) `<cVarName>` variable exists, this function returns the value that is assigned to it or `NIL` if no value is assigned. If the variable does not exist, a **recoverable** error is raised, that can be handled by properly prepared custom error handler (into which, for example, could be created _"on the fly"_ the missing variable, thus allowing to continue the processing).


* **__mvPut(`<cVarName>, <xValue>`) *➜* xValue**    
sets (assigns) a value `<xValue>` to the (public or private) variable `<cVarName>`. If the variable `<cVarName>` does not exist, it is created as _private_ and the value `<xValue>` assigned to it, unless the value type of `<cVarName>` is not of string type (hence cannot form a valid variable name), in which case a recoverable error is raised. The function, when successful, returns the assigned `<xValue>`.    
<u>Note:</u> in the entry of [__mvPut()](https://harbour.github.io/doc/harbour.html#__mvput) into [Harbour Reference Guide](https://harbour.github.io/doc/index.html) it is stated, incorrectly, that if the variable `<cVarName>` does not exist "it generates a runtime error".


* **__mvSetBase() *➜* NIL**     
 This is a "hacking" function, which changes base private offset, so all PRIVATE variables created inside the function that calls the `__mvSetBase()`, they not only **won't be released** upon exiting the function, but rather they **shall be inherited** by its caller.\
Needless to say that since this behavior breaks the standard which suggests that *every PRIVATE (and LOCAL) variable created inside a function is released (and cleared) upon exit off that function*, this __mvSetBase() function must be used with extreme care and only when you know what you're doing. 

<!--
__mvSetBase() 
This is the so called hacking function; it should be used very carefully and with full understanding of what you are doing, because it breaks the standard, the correct behavior of the program - changes the basic drift of the list of Private variables. The call of this function causes the fact that the Private variables created in the current function, are not released on a way out of it, but are inherited by the function, from which the current one was called. 

lIsByRef := hb_IsByRef( @cVarName ) 	Checks whether cVarName was transferred on the link, it must be passed by reference in the function hb_IsByRef().

-->

(to be completed...)

:back: **[[Home]]**