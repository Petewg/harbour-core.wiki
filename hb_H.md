:back: [[Home]]    

* **hb_HAllocate( `<hHash>, <nElements>`)**      
Pre-allocates space (memory) for `<nElements>` hash items. It's useful when you intend to add a set of new items because you will save time spent in grabbing each new element separately; preallocating elements may improve speed execution of program.   
**Note:** this function will not "truncate" or release (delete) items in the hash if the `<nElements>` required are less than the actual item count in the hash.

* **hb_Hash(`[ <Key1>, <Value1> ], [ <KeyN>, <ValueN> ], ...`) *➜* hsTable**       
Creates a hash array and, optionally, populates it with elements (pairs of keys and values).     
To initialize (create) a hash array, it is recommended to use literal `{=>}` instead of hb_Hash(). e.g.: `hHash := {=>}`.

* **hb_HAutoAdd(`<hHash>, [<lFlag>]`) *➜* lPreviousFlag**      
Sets the 'auto add' flag for the hash table.

* **hb_HBinary(`<hHash>, [<lFlag>]`) *➜* lPreviousFlag**   
Sets the 'binary' flag for the hash table.

* **hb_HCaseMatch(`<hHash>, [<lFlag>]`) *➜* lPreviousFlag**    
Sets the 'case match' flag for the hash table.

* **hb_HClear(`<hHash>`) *➜* hHash**        
Deletes all the elements in `<hHash>` leaving an empty hash.

* **hb_HClone(`<hHash>`) *➜* hsDestination**      
Creates a copy of a hash table.

* **hb_HCopy(`<hsDestination>, <hsSource>, [<nStart>], [<nCount>]`) *➜* hsDestination**     
Adds entries from the source hash table to the destination hash table.

* **hb_HDefault(`<hHash>, <DefaultValue>`) *➜* OldDefaultValye**     
Sets the default value assinged to new keys in a hash array. Returns the default value (if any).

* **hb_HDel(`<hHash>, <Key>`) *➜* hHash**      
Deletes a key and it’s associated value from a hash.

* **hb_HDelAt(`<hHash>, <nPosition>`) *➜* hHash**         
removes an entry from a hash table based on its index position.

* **hb_HEval(`<hHash>, <bBlock>, [<nStart>], [<nCount>]`) *➜* hHash**      
evaluates a code block across the contents of a hash table.

* **hb_HexToNum(`<cHexNumber>`) *➜* nNumber**      
converts an hexadecimal number into a decimal number.

* **hb_HexToStr(`<cHexValues>`) *➜* <cBytes>**        
converts a string of hexadecimal values into it's corresponding bytes stream. The inverse of 'hb_StrToHex()'.

* **hb_HFill(`<hHash>, <Value>`) *➜* hHash**       
sets the values of all the keys in `<hHash>` to `<xValue>`.

* **hb_HGet(`<hHash>, <Key>`) *➜* <xValue>**        
gets the value associated to a key. use hb_HGetDef() instead of this function, to avoid RTE when a value doesn’t exists.

* **hb_HGetDef(`<hHash>, <Key>, [<DefaultValue>]`) *➜* xValue|NIL**        
returns either the value within the hash table for the given key, or the default value `<DefaultValue>`
if the <Key> doesn’t exist. It returns NIL when both the `<Key>` doesn't exist and no `<DefaultValue>` passed.

* **hb_HGetRef(`<hHash>, <xKey>, [ @<xValue> ]`) *➜* <lFound>**        
returns .T. if <xKey> exists and optionally stores its value to `@<xValue>` which must be passed by reference to retain the stored value. If the key is not found, <xValue> will become NIL.

* **hb_HHasKey(`<hHash>, <xKey> [, @<nPos> ]`) *➜* lExists**        
returns .T. if `<xKey>` exists in the hash and stores its position to `@<nPos>` which must be passed by reference to retain the stored position. If the key doesn’t exists then `<nPos>` will be the position of the smaller nearest key.

* **hb_HKeepOrder(`<hHash> [ , <lKeepOrder> ]`) *➜* lPrevKeepOrder**        
Sets the `KEEPORDER` flag in a hash and returns the previous state. This flag controls the order by which the elements are stored in the hash. If the `KEEPORDER` flag is .T. then the order by which the elements are created or added will be preserved. If it is .F., then the elements of the hash will be sorted (other flags may affect the order such as the `BINARY` flag, the `CASEMATCH` flag, etc). This flag is enabled (.T.) by default.

* **hb_HKeyAt(`<hHash>, <nPosition>`) *➜* xKey**        
Retrieves the key at a given position in a hash. If hash is empty or nPosition is zero or greater than Len(hHash) RTE occurs (Bound error).

* **hb_HKeys(`<hHash>`) *➜* aKeys**        
returns an array with all the keys (not the associated values) of a hash.

* **hb_HMerge(`<hsDestination>, <hsSource>, <bBlock>|<nMethod>`) *➜* hsDestination**        
Merges `<hsSource>` hash into `<hsDestination>` hash. With the 3rd parameter can be optionally specified the merge mode. When source elements copied will substitute those with the same key in the destination hash.

* **hb_Hour(`<tTimeStamp>`) *➜* nHour**        
returns the hour (HH) part or "member" of a tTimeStamp.

* **hb_HPairAt(`<hHash>, <nPosition>`) *➜* aKeyValue**        
 returns a two-dimensional array of the key/value pair entry of the hash table.

* **hb_HPos(`<hHash>, <Key>`) *➜* nPosition**        
returns the position of `<xKey>` in the hash.

* **hb_HScan(`<hHash>, <uValue>|<bBlock> [, <nStart>, <nCount>], <lExact>`) *➜* nPosition**         
Scans the hash array values searching for `<uValue>` or you can pass a codeblock `<bBlock>` that receives the key, the value and the position of each element, and returns .T. if a match is found. The range of hash items to be scanned can be limited by the `<nStart>` and `<nCount>` parameters.    
The logical flag `<lExact>` determines if exact matching (or not) will be applied when searching for *strings or datetime or array or hashes*.

* **hb_HSet(`<hHash>, <Key>, <Value>`) *➜* hHash**       
Sets (or add) a key/value pair to `<hHash>`.

* **hb_HSort(`<hHash>`) *➜* hHash**           
Marks `<hHash>` hash for sorting. `BINARY` and `CASEMATCH` flags will affect the result.

* **hb_HValueAt(`<hHash>, <nPosition>, [<xNewValue>]`) *➜* <xValue>**        
Returns the value associated to the key at a given position in a hash. Optionally, you can set the new value <xNewValue> associated to the key at that position.

* **hb_HValues(`<hHash>`) *➜* aValues**          
returns an array with all the associated values (not the keys) of a hash.

**Note:** For detailed documentation about Harbour hashes please visit [Juan Gamero's site](https://github.com/zgamero/sandbox/wiki/2.7-Hashes)     

---

* **hb_hrbDo(`<pHbPCode> [, <...> ]`) *➜* xValue**        
executes pre-compiled code (p-code) and returns the value resulted by execution (if any). `<pHbPCode>` is a *pointer* to harbour p-code previously loaded using `hb_hrbLoad()`. The optional 2nd parameter `<...>` is a list of parameters that is passed to and used by executable p-code.

* **hb_hrbGetFunList(`<pHRB> [, <nType>]`) *➜* <aFuncList>**        
returns array of functions defined into p-code that has been loaded in memory pointed by `<pHRB>`. 
For available `<nType>` types, see HB_HRB_FUNC_* constants defined into `hbhrb.ch`.

* **hb_hrbGetFunSym(`<pHRB>, <cFuncName>`) *➜* sFuncName**        
returns symbolic name (type="S") of a function contained into `<pHRB>` p-code, that is, the 'cFuncName' itself with a prefix '@' and suffix `()`. e.g: "myFunc" *➜* `@MyFunc()`

* **hb_hrbLoad(`[ <nOptions>, ] <cHrbFileName> [, <xparamList...> ]`) *➜* pHbPCode**        
loads `<cHrbFileName>` and returns a <u>pointer</u> that can be passed to 'hb_hrbDo()' to execute loaded p-code. 
`<cHrbFileName>` is a `.hrb` file, that is, pre-compiled harbour binary (aka 'p-code'). `<xparamList...>` is list of parameters that will be passed to the INIT PROCEDURE of loaded p-code. `<nOptions>` is optional parameter (default=cHrbFileName), which affects binding mode of loaded p-code. (inspect HB_HRB_BIND_* constants defined into `hbhrb.ch` for supported options).

* **hb_hrbRun(`[ <nOptions>, ] <cHrbFileName> [, <xparams,...> ]`) *➜* retVal**        
gets the the data from a `.hrb` file, as specified by `<cHrbFileName>`, runs the p-code contained in it and returns the result of execution (if any). Refer to 'hb_hrbLoad()' above for `<nOptions>` and `<xparams,...>` explanation.

* **hb_hrbSignature() *➜* cSig**        
returns HRB file signature.

* **hb_hrbUnload(`<pHRB>`) *➜* NIL**      
unloads p-code from memory. loaded by hb_hrbLoad().

:back: [[Home]]   

