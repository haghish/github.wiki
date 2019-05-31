version: 1.2

Title
=====

__findall__ - a program to search for Stata pac
> kages on GitHub, Stata Journal, 
SSC, and the web. ths program is executed by __
> github search__ command, with 
the __net__ option and is not called on its own
> .

Syntax
======

> __findall__ _keyword_

Description
===========

__findall__ is a general command for searching 
> for Stata packages on variety of 
web hosts, including GitHub, Stata, SSC, etc. T
> he command wraps the Stata's 
search command and adds the results of __github
>  search__ command from the 
[github package](https://github.com/haghish/git
> hub). 

In addition, the command shows the date of the 
> last update of Stata modules on 
SSC as well as GitHub, allowing the users to ge
> t the most recent version of the 
package.  

Example
=================

    search for markdoc package on SSC and GitHu
> b and show the last update 
            . findall markdoc

Author
======

__E. F. Haghish__     
Center for Medical Biometry and Medical Informa
> tics     
University of Freiburg, Germany     
_and_        
Department of Mathematics and Computer Science 
>       
University of Southern Denmark     
haghish@imbi.uni-freiburg.de        

- - -

This help file was dynamically produced by 
[MarkDoc Literate Programming package](http://w
> ww.haghish.com/markdoc/) 
