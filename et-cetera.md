[[Home]]
<a name="Top"></a>
* [Harbour compiler options (switches)](#Switches)
* [Dynamicaly created #defines](#defines)
* [Dos Error Codes](#DosCodes)

----             
### Harbour compiler options (switches)<a name="Switches"></a>

Notes:   
1) All harbour compiler switches are prefixed by a minus `-` sign.   
       2) Any *trailing* minus `-` or plus `+` sign (where available) means `disable` or `enable` respectively.


```
Syntax:  harbour <file[s][.prg]|@file> [options]

Options:  
   -a               automatic memvar declaration
   
   -b               debug info
   
   -build           display detailed version info
   
   -credits         display credits
   
   -d<id>[=<val>]   #define <id>
   
   -es[<level>]     set exit severity
   
   -fn[:[l|u]|-]    set filename casing (l=lower u=upper)
   
   -fd[:[l|u]|-]    set directory casing (l=lower u=upper)
   
   -fp[:<char>]     set path separator
   
   -fs[-]           turn filename space trimming on or off (default)
   
   -g<type>         output type generated is <type> (see below)
   
      -gc[<type>]       output type: C source (.c) (default)
                        <type>: 0=compact (default) 1=normal 2=verbose
                            3=generate real C code
      -gh               output type: Harbour Portable Object (.hrb)
      -gd[.<destext>]   generate dependencies list into (.d) file
      -ge[<mode>]       error output <mode>: 0=Clipper (default)
                                             1=IDE friendly
                                       
   -i<path>         #include file search path
   
   -i[-|+]          disable/enable support for INCLUDE envvar
   
   -j[<file>]       generate i18n gettext file (.pot)
   
   -k<mode>         compilation mode (see below)
      -kc               clear all flags (strict Clipper mode)
      -kh[-]            Harbour mode (default)
      -ko[-]            allow operator optimizations
      -ki[-]            enable support for HB_INLINE (default)
      -kr[-]            runtime settings enabled
      -ks[-]            allow indexed assignment on all types
      -kx[-]            extended Xbase++ mode (default)
      -ku[-]            strings in user encoding
      -kd[-]            accept macros with declared symbols
      -km[+]            turn off macrotext substitution
      -kj[+]            turn off jump optimization in pcode
      
   -l               suppress line number information
   
   -m               compile module only
   
   -n[<type>]       no implicit starting procedure
                    <type>: 0=no implicit starting procedure
                            1=no starting procedure at all
                            2=add starting procedure if necessary
                            
   -o<path>         object file drive and/or path
   
   -p[<path>]       generate pre-processed output (.ppo) file
   
   -p+              generate pre-processor trace (.ppt) file
   
   -q               quiet
   
   -q0              quiet and don't display program header
   
   -q2              disable all output messages
   
   -ql              hide line counter gauge
   
   -r:<max>         set maximum number of preprocessor iterations
   
   -s[m]            syntax check only [minimal for dependencies list]
   
   -u[<file>]       use command def set in <file> (or none)
   
   -u+<file>        add command def set from <file>
   
   -undef:<id>      #undef <id>
   
   -v               variables are assumed M->
   
   -w[<level>]      set warning level number (0..3, default 1)
   
   -z               suppress shortcutting (.and. & .or.)
   
   @<file>          compile list of modules in <file>
```

[Back to Top](#Top)

---------------------------   
### Dynamicaly created #defines<a name="defines"></a>

Harbour preprocessor recognizes several dynamically created #defines which <q>hold</q> special internal information about code being executed, the compilation environment and such.
These #defines can then used inside user code by their literal <s>definitions</s> identifiers.   
Some of the most common of them are:


**\_\_FILE__** and **\_\_LINE__**    
The full pathname of compiled source file as well as the line into that source where the \__LINE__ identifier *is encountered*.     
f.e.: `? __FILE__ , __LINE__` --> `C:\dev\myapp\main.prg           32`      
(can be particularly useful f.e. in debugging)
(*see also: ProcName() & ProcLine() functions*)

**\_\_DATE_\_** and  **\_\_TIME__**      
the build date and time, that is, the date-time when the particular .prg file (into which the \_\_DATE_\_ and/or \_\_TIME__ literals are encountered), was compiled, in the form: **`YYYYMMDD`** and **`HH:MM:SS`** respectively.       
f.e.: `? __DATE__ , __TIME__` -->  `20160824 12:27:30`    
(potentially useful f.e. in application versioning). 

**\_\_HARBOUR__**  
the *decimal* representation of the *hexadecimal* harbour version used to compile the source. (Three bytes: Major + Minor + Release). For example:    
`? __HARBOUR__` --> `197120`      
for `harbour 3.2` it will return `197120` which is `0x030200` in Hexadecimal notation,       
"deciphered" as: MajorVersion =`03` MinorVersion =`02` Release =`00`      
whereas for `harbour 3.4` (Viktor's fork) it will be: `197632` or `0x030400` in Hexadecimal.     
(*see also hb_Version() & Version() functions*)

[Back to Top](#Top)   

---------------
###Dos Error Codes <a name="DosCodes"></a>

|Code|Description|Code|Description|  
|:-----|:-------------------------------|:-----|:-------------------------------|   
|01| Function number invalid|02| File not found|  
|03| Path not found|04| Too many open files| 
|05| Access denied|06| Handle invalid| 
|07| Memory control blocks destroyed|08| Insufficient memory| 
|09| Memory block address invalid|10| Environment invalid| 
|11| Format invalid|12| Access code invalid| 
|13| Data invalid|14| Unknown unit| 
|15| Disk drive invalid|16| Attempted to remove current directory| 
|17| Not same device|18| No more files| 
|19| Write-protected disk|20| Unknown unit| 
|21| Drive not ready|22| Unknown command| 
|23| Data error (CRC)|24| Bad request-structure length| 
|25| Seek error|26| Unknown media type| 
|27| Sector not found|28| Printer out of paper| 
|29| Write fault|30| Read fault| 
|31| General failure|32| Sharing violation| 
|33| File-lock violation|34| Disk change invalid| 
|35| FCB unavailable|36| Sharing buffer exceeded| 
|37-49| Reserved|50| Unsupported network request| 
|51| Remote machine not listening|52| Duplicate name on network| 
|53| Network name not found|54| Network busy| 
|55| Device no longer exists on network|56| NetBIOS command limit exceeded| 
|57| Error in network adapter hardware|58| Incorrect response from network| 
|59| Unexpected network error|60| Remote adapter incompatible| 
|61| Printer queue full|62| Not enough room for print file| 
|63| Print file was deleted|64| Network name deleted| 
|65| Network access denied|66| Incorrect network device type| 
|67| Network name not found|68| Network name limit exceeded| 
|69| NetBIOS session limit exceeded|70| Temporary pause| 
|71| Network request not accepted|72| Print or disk redirection paused| 
|73-79| Reserved|80| File already exists| 
|81| Reserved|82| Cannot make directory| 
|83| Fail on Int 24H (critical error handler)|84| Too many redirections| 
|85| Duplicate redirection|86| Invalid password| 
|87| Invalid parameter|88| Net write fault|

[Back to Top](#Top)    
[[Home]]