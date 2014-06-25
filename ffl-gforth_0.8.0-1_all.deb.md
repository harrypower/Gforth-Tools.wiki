### This is Forth Foundation library version 0.8.0 that is configured for Gforth and is installable as a debian package!  <br>
Note the files will be installed at /usr/share/gforth/site-forth/ffl directory.  This will work as is with Gforth version 0.7.0.  This will not however work with other versions of Gforth.  All that needs to be done to make this work with version 0.7.3 Gforth for example is to copy the files to /usr/local/share/gforth/site-forth/ffl directory. <br>
### To use the library in Gforth you simply require or include the module you want as follows:  <br>
`require ffl/str.fs`  \ this would be to include the string library <br>
`require ffl/ffl.fs`  \ this would include all the foundation library at once <br>
`require /usr/share/gforth/site-forth/ffl/str.fs`  \ this would include the string library on version 0.7.0 and 0.7.3 Gforth.  You could use this method on version 0.7.3 rather then copying the files over to /usr/local/gforth/site-forth/ffl directory as mentioned above. <br>

### The library can be installed as follows at the command line: <br>
`sudo ./install-ffl` <br>
### The library can be uninstalled as follows at the command line: <br>
`sudo ./uninstall-ffl` <br>

