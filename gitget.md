_v. 1.1_ 

Title
====== 

__gitget__ - install or update a package from G
> itHub using the _packagename_ only 

Syntax
------ 

> __gitget__ _packagename_ [, stable version(_s
> tr_) ]

_options_

| _option_          |  _Description_           
>                                              
>    |
|:------------------|:-------------------------
> ---------------------------------------------
> ---|
| stable            | installs the latest stabl
> e release. otherwise the main branch is insta
> lled |
| **v**erson(_str_) | specifies a particular st
> able version (release tags) for the installat
> ion |


Description
-----------

__github__ is a wrapper for [github install](he
> lp github) command. it uses the 
__gitget.dta__ data set, which is installed wit
> h __github__ package to obtain 
the _username/reponame_ of the package. if mult
> iple packages with identical name 
are found, the command describes them in a tabl
> e without installing any module.  

by default, the command installs the developmen
> t version of a repository. if you 
wish to install a stable release rather than th
> e developmnt version, add the 
__stable__ option or specify the version within
>  the __version__ option. 

Example
----------

    installing markdoc package and its dependen
> cies
            . gitget markdoc
                                    
    installing the latest stable version of mar
> kdoc package and its dependencies
            . gitget markdoc, stable

Author
------

E. F. Haghish   
University of Göttingen    
haghish@med.uni-goettingen.de    

- - -

This help file was dynamically produced by 
[MarkDoc Literate Programming package](http://w
> ww.haghish.com/markdoc/) 
