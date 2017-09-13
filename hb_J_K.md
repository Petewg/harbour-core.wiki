:back: [[Home]]   

* **hb_jsonDecode(`<cJSON>, <@xValue>, [<cdpID>]` ) *➜* nLengthDecoded**     
decodes the `<cJSON>` encoded string and stores decoded values into the `<xValue>` variable (usually a [hash array](./hb_H/#hashes)), which must be passed by reference. Returns the number of processed symbols. 

* **hb_jsonEncode(`<xValue>, [<lHuman>], [<cdpID>]` ) *➜* cJSON**          
encodes `<xValue>` to JSON format. `<lHuman>` if set to .T., makes the output string more human-readable, (default is .F.). Code-blocks are stored as "null", object as arrays (methods are not recorded). 

---

* **hb_keyChar(` <nKey> `) *➜* <cChar>**     

* **hb_keyClear() - NIL**       
clears all pending keys from keyboard buffer; equivalent to "CLEAR TYPEAHEAD" command.

* **hb_keyCode(` <cChar> `) *➜* <nExtKey>**       
It helps replacing Asc() calls in Unicode apps where it's used to convert characters (f.e. hotkeys) to keyboard codes.

* **hb_keyExt()**         

* **hb_keyIns()**        
works like hb_KeyPut() but numeric key values puts at the beginning of keyboard buffer. It does not clear keyboard buffer contents.

* **hb_keyLast() *➜* nCode**        
returns `nCode` of last key pressed. similar to LastKey()

* **hb_keyMod(` <nExtKey> `) *➜* nModifiers**        
extracts keyboard modifiers (HB_KF_*) from extended key code.

* **hb_keyNext(` [<nEventMask>] `) *➜* nKey**        
returns next key of keyboard buffer without removing it.

* **hb_keyPut(`<xValue>`) *➜* NIL**    
can be used instead of KEYBOARD/__KEYBOARD(), for adding Inkey() codes to the keyboard buffer whose values are outside the range of 1 to 255. 
`<xValue>` can be numeric, string or array with string elements. strings converted internally into key codes before passed to keyboard. 

* **hb_keySetLast(` <nKeyCode> `)**       

* **hb_keyStd(` <nExtKey> `) *➜* nClipKey**         

* **hb_keyVal(`<nExtKey>`) *➜* nKeyVal | nCharVal**        

:back: [[Home]]
