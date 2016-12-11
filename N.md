[Back to Home](https://github.com/Petewg/harbour-core/wiki)    
* **NetErr( `<lNewError>` ) -> lError**       
checks if a database command (f.e.; 'use' or 'append') has failed in a network operation and optionally sets new error status.

* **NetName() -> cWorkstationName**        

* **NextKey( `[<nInputMask>]` ) -> nInkeyCode**          
returns the value of the next key in the buffer without extracting it.

* **NoSnow(<lToggle>) -> NIL**        
('CGA', anyone?)

* **NToCDoW( `<nDayOfWeek>` ) -> cDay**         
returns the day name of `<nDayOfWeek>`. returns empty string on empty/invalid (not in range 1-7) `<nDayOfWeek>`.

* **NToCMonth( `<nMonth>` ) -> cMonth**       
the month name of `<nMonth>`. returns empty string on empty/invalid `<nMonth>` (e.g. not in range 1-12)

* **NumButtons() -> nButtons**      
returns the number of buttons that a mouse has! 
