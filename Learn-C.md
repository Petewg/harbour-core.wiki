 A draft page, with **links** of «worth to read» articles/forum-messages/blog-posts/documentation-excerpts etc.   They're mostly **C-oriented**, and are cited here with no particular order.   

<sub>*[since you're being a Harbour programmer, the next stop and a great favour you'd probably want to offer to yourself (if not already have done that), is to learn **C language**. In fact, there are good reasons <u>[why](https://en.wikibooks.org/wiki/C_Programming/Why_learn_C%3F)</u> you have to do it.]* [\[*\]][id1]</sub>

 

***
  * [C Programming wikiBook](https://en.wikibooks.org/wiki/C_Programming)
  * [C Programming](http://www.eskimo.com/~scs/cclass/) 
  * [C Programming Reference Guide](http://os.camden.rutgers.edu/c_resources/c_manual/C/)
  * [*The Ten Commandments for C Programmers*](https://web.cs.dal.ca/~jamie/UWO/C/the10fromHenryS.html) (old and <s>perhaps</s> "rusty", like all "Commandments", still useful though.)
  * [Notes on Programming in C](http://www.lysator.liu.se/c/pikestyle.html)
  * [Modern C (pdf)](http://icube-icps.unistra.fr/img_auth.php/d/db/ModernC.pdf) (*recommended*, <small>particularly for local off-line use</small>)
  * [C libraries indexed](http://www.codecogs.com/library/computing/c/index.php)
  * [C Programming tutorial](http://gd.tuwien.ac.at/languages/c/programming-bbrown/cstart.htm)   
    
  * [The Development of the C Language](http://csapp.cs.cmu.edu/3e/docs/chistory.html) (by [Dennis M. Ritchie](https://en.wikipedia.org/wiki/Dennis_Ritchie))

---
  * [GCC Command line Options](https://gcc.gnu.org/onlinedocs/gcc-2.95.2/gcc_2.html#SEC2)
  * [15 Most Frequently Used GCC Compiler Command Line Options](http://www.thegeekstuff.com/2012/10/gcc-compiler-options/)
  * [ISO C documentation](http://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf#page=19)
---
C-source code snipets etc.
  * ["Where is some C code I can study and learn from?"(1)](http://www.eskimo.com/~scs/src/)
  * ["Where is some C code I can study and learn from?"(2)](https://github.com/ronreiter/interactive-tutorials/tree/master/tutorials/learn-c.org/en)
  * ["Where is some C code I can study and learn from?"(3)](http://os.camden.rutgers.edu/c_resources/c_manual/C/EXAMPLES/examples.html)
  * ["Where is some C code I can study and learn from?"(4)(zip file)](ftp://ftp.eskimo.com/home/scs/c-faq.com/book/cfaq.zip)
  * [...programming exercises and solutions in C](http://www.codeforwin.in/2015/05/basic-programming-practice-problems.html)
  * [The Snippets Collection (outdated, yet useful somehow)](http://www8.cs.umu.se/~isak/snippets/)
  * [Rosetta Code](https://rosettacode.org/wiki/Category:C)
  * [CCAN](http://ccodearchive.net/) (also in [GitHub](https://github.com/rustyrussell/ccan))
  * [C Tutorials (with some interesting C-samples)](https://www.codingunit.com/category/c-tutorials)
  * [C Algorithms](https://github.com/fragglet/c-algorithms) (see also the many forks of this repo).

  * [GitHub Gist 1 <img src="https://gist.github.com/fluidicon.png" width="24" height="24"> ](https://gist.github.com/search?p=24&q=language%3Ac+size%3A%3E1000&utf8=%E2%9C%93) and [2 <img src="https://gist.github.com/fluidicon.png" width="24" height="24"> ](https://gist.github.com/search?p=24&q=language%3Ac+anon%3Atrue+size%3A%3E1000&utf8=%E2%9C%93)

  * [C Programming Examples and Tutorials](http://www.dailyfreecode.com/Tutorial/Easy-C_Programming-15.aspx)

  * [C Programming Examples](https://www.programiz.com/c-programming/examples)
---
  * [Format-string spefifiers (*printf()* etc.)](https://wpollock.com/CPlus/PrintfRef.htm#printfConv)
    * Remark: Under `MinGW gcc`, in order to enable/utilize "new" C99 *length modifiers* like f.e. `hh` `ll` `z`, must the `_ISOC99_SOURCE` [feature test macro](http://www.gnu.org/software/libc/manual/html_node/Feature-Test-Macros.html) been defined, since it's **not** defined by default; this can be done either by adding a line `#define _ISOC99_SOURCE` on top of source code (preferably before any #include \<headerfile\>) or by using `-D_ISOC99_SOURCE` command line switch. e.g.: *gcc src.c [-options...] -D_ISOC99_SOURCE*   
  * [C Operator Precedence and Associativity Chart](https://wpollock.com/CPlus/C-Op-Chart.htm)

  * [ASCII control codes](https://en.wikipedia.org/wiki/C0_and_C1_control_codes#C0_.28ASCII_and_derivatives.29)
---
  C Q&A
  * [Frequently Asked Questions (comp.lang.c)](http://c-faq.com/)
  * [Infrequently Asked Questions (...)](http://www.seebs.net/faqs/c-iaq.html)
  * [stackoverflow](https://stackoverflow.com/tags/c/info)
  * [reddit](https://www.reddit.com/r/C_Programming/)
---

  **C-pointers.** The great hassle (...while trying to ["*ride the bicycle!*"](http://publications.gbdirect.co.uk/c_book/chapter5/pointers.html)) 😈  
  * [C Pointers Fundamentals](http://www.thegeekstuff.com/2011/12/c-pointers-fundamentals/)
  * [The C book (chap: Pointers)](http://publications.gbdirect.co.uk/c_book/chapter5/pointers.html)
  * [A Tutorial on Pointers and Arrays in C](http://pweb.netcom.com/~tjensen/ptr/pointers.htm)
  * [What are the barriers to understanding pointers...](https://stackoverflow.com/questions/5727/what-are-the-barriers-to-understanding-pointers-and-what-can-be-done-to-overcome)
  * [Pointer declaration](http://en.cppreference.com/w/c/language/pointer)
  * [Pointers and const Type Qualifier](https://randu.org/tutorials/c/pointers.php)
  * [**Function Pointers!**](http://www.zentut.com/c-tutorial/c-function-pointer/) *(see also and [here](http://beginnersbook.com/2014/01/c-function-pointers/))*
---
  * [Improving and Fixing C Code](https://web.cs.dal.ca/~jamie/UWO/C/improvecode.html)
---
  * [What is the difference between a definition and a declaration?](https://stackoverflow.com/questions/1410563/what-is-the-difference-between-a-definition-and-a-declaration)
  * [Printing all environment variables in C / C++](https://stackoverflow.com/questions/2085302/printing-all-environment-variables-in-c-c)
  * [What is the difference between #include \<filename\> and #include “filename”?](https://stackoverflow.com/questions/21593/what-is-the-difference-between-include-filename-and-include-filename)

  * [What is a mutex?](https://stackoverflow.com/questions/34524/what-is-a-mutex) ([along with a ... hilarious, yet plainly understandable answer!](https://stackoverflow.com/a/34558))

  * [The ternary (conditional) operator in C](https://stackoverflow.com/questions/758849/the-ternary-conditional-operator-in-c)

---
## Not C-connected topics
  * [(Do you ever wondered) what's the difference between <u>**.cmd** & **.bat**</u> files?](https://stackoverflow.com/questions/148968/windows-batch-files-bat-vs-cmd)   
   <sup>(sort answers below:)</sup>   
     - Under some circumstances, they're handling **ERRORLEVEL** in a **different** way.
     - Furthermore, an **\*.bat** file takes execution **precedence**, when inside the hosting folder there exist both a **.bat** and a **.cmd**, with identical filenames. (e.g.: when into the working folder an **xyz.bat** coexists with an **xyz.cmd** then typing just **xyz** it is the **xyz.bat** that will be run. In order to run **xyz.cmd**, requires to type its name along with its extension: **xyz.cmd**.

---
* [The Jargon File](http://www.catb.org/jargon/html/index.html)   
* [How To Ask Questions The Smart Way](http://www.catb.org/~esr/faqs/smart-questions.html)
* [ ..looking for a free digital certificate? <img src="https://letsencrypt.org/images/letsencrypt-logo-horizontal.svg" width="140" height="18">](https://letsencrypt.org/about/) 

---

* [Read the Docs](https://readthedocs.org/)   
<sup>Create, host, and browse documentation.</sup>    


             
[(more to come..)](http://www.catb.org/jargon/html/graphics/76-05-01.png)   

:back: [[References]]

[id1]: https://github.com/Petewg/V-harbour-core/wiki/Learn-C "and... probably the \"after next\" step might be to learn LISP :-)"

----------------
     <sub><sub>[*«... intuitively speaking, **`C`** might be regarded as being for the programming languages, what the **`ancient Greek`** is for most human (western) languages: vigorously concise,</sub></sub>  
         <sup><sup>rigorously severe, inviolably perfect; indeed a constant, diachronic, almost atavistic point of retroactive reference, each in their own area.»* (~08/2017)]</sup></sup>
