_v. 1.1_ 

Title
====== 

__gitget__ - install or update a package from GitHub using the _packagename_ only 

Syntax
------ 

> __gitget__ _packagename_ [, stable version(_str_) ]

_options_

| _option_          |  _Description_                                                           |
|:------------------|:-------------------------------------------------------------------------|
| stable            | installs the latest stable release. otherwise the main branch is installed |
| **v**erson(_str_) | specifies a particular stable version (release tags) for the installation |


Description
-----------

__github__ is a wrapper for [github install](help github) command. it uses the 
__gitget.dta__ data set, which is installed with __github__ package to obtain 
the _username/reponame_ of the package. if multiple packages with identical name 
are found, the command describes them in a table without installing any module.  

by default, the command installs the development version of a repository. if you 
wish to install a stable release rather than the developmnt version, add the 
__stable__ option or specify the version within the __version__ option. 

Example
----------

    installing markdoc package and its dependencies
            . gitget markdoc
                                    
    installing the latest stable version of markdoc package and its dependencies
            . gitget markdoc, stable

Author
------

E. F. Haghish   
University of Göttingen    
haghish@med.uni-goettingen.de    

- - -

This help file was dynamically produced by 
[MarkDoc Literate Programming package](http://www.haghish.com/markdoc/) 
