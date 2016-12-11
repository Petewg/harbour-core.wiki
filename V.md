[Back to Home](https://github.com/Petewg/harbour-core/wiki)    
* **Val(`<cNumber>`) -> nNumber**         
returns the numeric value of `<cNumber>`. If <cNumber> does not represent a number, the return value is `0` zero.

* **ValType(`<exp>`) -> cType**      
returns the type of `<exp>`.         
supported types: A=array, B=codeblock, C=character string, D=date, T=timestamp, H=hash, L=logical, M=memo, N=numeric,  U=undefined or NIL, O=object, P=pointer to function, procedure or method, S=symbolic name.

* **Version() -> cVersion**       
returns the Harbour version. See [`hb_Version()`](https://github.com/Petewg/harbour-core/wiki/hb_V*) for more options.
