This is a gforth library to access sqlite3.  Currently it works on Raspbian for Raspberry pi hardware.  This is debian wheezy flavored linux.  Do the following to use the library: 
* sudo  apt-get install sqlite3 libsqlite3-dev  
These are the sqlite3 parts needed now use the library like this in Gforth:
* include sqlite3_gforth_lib.fs  
I will document how to use it here once i get more of the interface niceness figured out!
If you make changes to sqlite3_gforth_lib.fs you will need to clean out the old library before using the above include.  Do this by running this:  
* sudo ./clean_mysqlite3_gforth_lib   
This is a bash like script that just simply removes the old librarys from the system!