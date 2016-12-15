Back To [[APIs]]
###Dynamic symbol table management

* **__dynsCount()-> nSymbols**     
How much symbols do we have? 

* **__dynsGetIndex( cSymbol ) -> ndsIndex**     
index number of cSymbol

* **__dynsGetName( ndsIndex ) -> cName**     
Get name of symbol

* **__dynsIsFun( cSymbol|ndsIndex) -> lIs**     
returns .T. if a symbol has a function/procedure pointer, given its name.

* **__dynsGetPRF( ndsIndex) -> aInfo**     
profiler: It returns an array with a function or procedure called and consumed times { nTimes, nTime }, given the dynamic symbol index.

* **__dynsN2Ptr( cSymbol ) -> pSymbol**     
name to pointer conversion

* **__dynsN2Sym( cSymbol ) -> sSymbol**     
name to symbol

* **__dynsP2Name( pSymbol ) -> cName**     
pointer to name

* **__dynsVerify() -> nResult**     
internal function used to debug dynamic symbol integrity. Returns `0`=Ok, `< 0`=Problem?

Back To [[APIs]]   