version: 1.2

Title
=====

__findall__ - a program to search for Stata packages on GitHub, Stata Journal, 
SSC, and the web. ths program is executed by __github search__ command, with 
the __net__ option and is not called on its own.

Syntax
======

> __findall__ _keyword_

Description
===========

__findall__ is a general command for searching for Stata packages on variety of 
web hosts, including GitHub, Stata, SSC, etc. The command wraps the Stata's 
search command and adds the results of __github search__ command from the 
[github package](https://github.com/haghish/github). 

In addition, the command shows the date of the last update of Stata modules on 
SSC as well as GitHub, allowing the users to get the most recent version of the 
package.  

Example
=================

    search for markdoc package on SSC and GitHub and show the last update 
            . findall markdoc

Author
======

__E. F. Haghish__     
Center for Medical Biometry and Medical Informatics     
University of Freiburg, Germany     
_and_        
Department of Mathematics and Computer Science       
University of Southern Denmark     
haghish@imbi.uni-freiburg.de        

- - -

This help file was dynamically produced by 
[MarkDoc Literate Programming package](http://www.haghish.com/markdoc/) 
