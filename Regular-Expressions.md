:back: **[[Home]]**

### Harbour Regular Expressions <a name="TopOfPage"></a>

**Note:** functions found below, presented as a synoptic list, came from [Juan Gamero's site](https://github.com/zgamero/sandbox/wiki/X_RegularExpressions) and are cited here to be used **as a quick reference.** Should you be interested for an extensive documentation about Harbour Regular Expressions, then it's preferable (and strongly recommended) to visit [his page!](https://github.com/zgamero/sandbox/wiki/X_RegularExpressions) You can, also, take a look at this [Regular Expressions quick reference](https://www.regular-expressions.info/refquick.html). 

* **hb_RegExComp( `<cPattern> [, <lCaseSensitive>, <lMultiLine>]` ) *➜* pCompRegex**     
compiles a regular expression pattern.    
`<cPattern>` is the regular to be compiled.    
`<lCaseSensitive>` specifies whether compiled reg-expression will be case-sensitive or not. (default `.T.`)      
`<lMultiLine>` specifies wheter the compiled reg-expression will use the multi-line mode for matching. (default `.F.`)   
returns `POINTER` to regex-code.

* **hb_IsRegEx( `<uExp>` ) *➜* lIsCompRegEx**        
returns `.T.` if `<uExp>` is a *compiled* regular expression, otherwise `.F.`

* **hb_RegEx(`<hRegEx>|<cRegEx>, <cText> [ , <lCaseSensitive>, <lMultiLine> ]`) *➜* aMatch**       
1st param is the matching pattern and can be a compiled (`<hRegEx>`) or a raw (`<cRegEx>`) regular expression.    
2nd param `<cText>` is the string that is being scanned for matches.    
returns an array of strings with the first full-match text and it’s corresponding sub-matches texts, if any.    
Structure of the array that is returned: `aMatch := { cFullMatch [, cSubMatch1, ..., cSubMatchN] }`      
If no match found, the returned array will be empty. 

* **hb_RegExAll(`<hRegEx>|<cRegEx>, <cText> [, <lCaseSensitive>, <lMultiline>, <nMaxMatches>, <nGetMatch>, <lOnlyMatch>]`) *➜* aMatches**       
returns array of arrays with all the matches of the pattern in the string. `<nMaxMatches>` limits the number of matches to be found.        
Structure of the array that is returned: `aMatch := { {cFullMatch1 [, cSubMatch1, ..., cSubMatchN]}, {...} }`       
If no match found, returned array will be empty. (for details about optional params, refer to Juan's relevant page).

* **hb_RegExLike(`<hRegEx>|<cRegEx>, <cText> [, <lCaseSensitive>] [, <lMultiLine>]`) *➜* lMatches**     
returns .T. if a compiled (`<hRegEx>`) or a raw (`<cRegEx>`) regular expression matches the complete content 
of `<cText>`.

* **hb_RegExHas(`<hRegEx>|<cRegEx>, <cText> [, <lCaseSensitive>] [, <lMultiLine>]`) *➜* lMatches**      
returns .T. if a compiled (`<hRegEx>`) or a raw (`<cRegEx>`) regular expression is found in `<cText>`.

* **hb_RegExSplit(`<hRegEx>|<cRegEx>, <cText> [, <lCaseSensitive>] [, <lMultiLine>] [, <nMaxMatches>]`) *➜* aChunks**   
returns an array of strings where each element is the sub-string between matches. 
In other words, each match of the pattern in `<cText>` will act as a separator and 
the text not included in the match will be returned.     
`<nMaxMatches>` are the maximum matches allowed as separators after wich there won’t be any more matches. 
If `<nMaxMatches>` is not specified, there is no limit for separators matching.

* **hb_RegExAtX(`<hRegEx>|<cRegEx>, <cText> [, <lCaseSensitive>] [, <lMultiLine>]`) *➜* aMatch**     
Returns an array with the first match and the corresponding sub-matches (if any) with the starting 
and ending position of each one (absolute positions in `<cText>`).

* **hb_AtX(`<cRegEx>, <cString>, [<lCaseSensitive>], [@<nStart>], [@<nLen>]`) *➜* cFoundString|NIL**   
searches within `<cString>` string for a sub-string matching with `<cRegEx>` regular expression.
Returns `cFoundString` if found, otherwise `NIL`

[Back to top](#Top)
        
:back: **[[Home]]**
