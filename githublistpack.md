_v. 1.0.0_

Title
=====

__githublistpack__ - mines the GitHub API for S
> tata repositories

Syntax
======

> __githublistpack__ [ _keyword_ ] [, _options_
>  ]


Description
===========

__githublistpack__ searches for repositories on
>  GitHub within 
a limited time frame (i.e. _duration_). It can 
> save and update
the results in a data set. It also provides opt
> ions for 
narrowing down or expanding the search. 

Options
=======

| _option_      |  _Description_               
>                                             |
|:--------------|:-----------------------------
> --------------------------------------------|
| language(_str_)   | specifies the programming
>  language of the repository. the default is _
> _Stata__ |
| in(_str_) | specifies the domain of the searc
> h which can be __name__, __description__, __r
> eadme__, or __all__ |
| all | shows repositories that lack the __pkg_
> _ and __stata.toc__ files in the search resul
> ts |
| duration(_num_) | search time frame in number
>  of days. the default is __1__ |
| delay | number of miliseconds to let the API 
> rest after each search. the default is 10000 
> ms |
| save | saves the search results in a data set
>  |
| replace | replaces existing data set |
| append | appends results to an existing data 
> set |
| created(_str_) | initial date for beginning o
> f the search |
| pushed(_str_) | initial pushing date of the r
> epository, which is useful for updating the a
> rchive |
| reference(_str_) | initial date. if missing, 
> it is set to __"2012.01.01"__ |
| perpage(_num_) | maximum number of returned r
> esults (check GitHub API limits)  |
| quite | avoids output log |
| debug | detailed output log |

Example(s)
=================

__examples of mining Stata packages on packages
> __ 

    list all GitHub repositories in Stata langu
> age 
            . githublistpack , language(Stata) appe
> nd replace   ///
              save("repolist") duration(1) all in(a
> ll) perpage(100)

    search for repositories created from 2019 o
> n  
            . githublistpack , language(Stata) appe
> nd replace   ///
              save("update") duration(1) all in(all
> )            ///
              reference("2019-01-01") perpage(100)
                    
Author
======

E. F. Haghish   
Department of Mathematics and Computer Science 
> (IMADA)    
University of Southern Denmark    

- - -

This help file was dynamically produced by 
[MarkDoc Literate Programming package](http://w
> ww.haghish.com/markdoc/) 
