* **This file has two sets of words for creating and managing named semaphores in linux.**
* This named semaphore functionality is done by directly accessing the librt functions in c for semaphores.  This is done with a shared library that is created the first time this file is compiled into your project.  This shared library is called mysemaphore and is stored at /root/.gforth/libcc-named/.libs directory.  Also the directory called /root/.gforth/libcc-named/ is used to compile the shared library.  This means that if you wanted to change something in these words you would need to remove the shared library so it could be recompiled with librt and relinked to work properly.  This can be done by using the basic batch file called clean_mysemaphore_lib in this repository.  Just run this clean_mysemaphore_lib file and next time your code accesses this Named_Semaphore.fs file it will recompiled and recreate the shared library and relink everything at that time.<br>

### Named Semaphore direct access words <br>
_(Note some of these words use the memory locations of pad in gforth so realize pad maybe clobbered!)_ <br>
* semaphore-constants ( -- noflag asem_t* ) 
   Simply returns the system oflag value and the SEM_FAILED value.  These are used internally in other words below.
* semaphore-op-existing ( caddr u -- asem_t* nflag ) 
   Opens an existing named semaphore in the system.
* semaphore-mk-named ( caddr u nvalue -- asem_t* nflag )
   Creates a named semaphore in the system.
* semaphore@ ( asem_t* -- nvalue nflag )
   Accesses a names semaphores value but uses the ponter to the semaphore for access.  You get the pointer when you create it or open an existing one.
* semaphore-close ( asem_t* -- nflag )
   Closes access to the semaphore but does not removed the semaphore from the system.
* semaphore-delete ( caddr u -- nflag )
   This word will remove the semaphore from the system but you need the name of semaphore not the pointer!
* semaphore+ ( asem_t* -- nflag )
   Addes 1 to a semaphore.
* semaphore- ( asem_t* -- nflag )
   Decrement a semaphore by one but note that this word blocks.
* semaphore-try- ( asem_t* -- nflag )
   Non Blocking semaphore decrement.  

#### Use like this:
   variable mysemapointer  \ basic gforth variable <br>
   s" asema" 872 semaphore-mk-named [if] drop [then] mysemapointer @ [then] \ this would store the handle for the semaphore named asema in mysemapointer if it was created in the system correctly! <br> 
   mysemapointer @ semaphore@ [if] drop s" semaphore can't be retrieved!" type [else] s"Semaphore value is " type . [then] <br>
   Basically you can see that you need to manage the storage of the semaphore pointer and the string name for the semaphore in your own way! See below for a structure that does this somewhat for you!


### Named Semaphore variable like access words
_(Note these words do not use pad because they use the structure that sema% or $sema% make!)_
* sema% ( compilation. "semaphore-name" -- : run-time. -- asema% )
   Makes a structure in Gforth to hold the semaphore access information used in the following words.  Note the name of the semaphore that would be made with this structure is the name of the structure.
* $sema% ( compilation. caddr u -- : run-time. -- asema% ) 
   Makes a structure in Gforth to hodl the seamphore access information just like sema% but you can give the semaphore a name that is not the same as the structure as in sema%.
* sema-mk-named ( nvalue asema% -- nflag )
   Takes structure and makes a new semaphore with the value given.
* sema-op-exist ( asem% -- nflag )
   Opens an existing named semaphore.
* sema@ ( asema% -- nvalue nflag )
   Retrieves the current value of the named semaphore in the structure.
* sema-close { asema% -- nflag }
   Closes access to a named semaphore but does not remove it from the system.
* sema+ { asema% -- nflag }
   Increment a named semaphore.
* sema- { asema% -- nflag }
   Decrement named semaphore.  Note this blocks.  
* sema-try- { asema% -- nflag }
   Decrement named semaphore but this word does not block.
* sema-delete { asema% -- nflag }
   Remove a named semaphore from the system. 

#### Use like this: <br>
sema% asemaphore           \ makes structure to hold semaphore stuff named "asemaphore" in dictionary.  Will return asema% or the address of the structure when used! <br>
s" asemaphore" $sema%      \ you can use this to create the semaphore structure aslo.  This allows you to use caps in semaphore name but remember gforth stores names without caps so the created structure can be accessed without caps. <br>
593 asemaphore sema-mk-named . \ you will show false if asemaphore was created with value 593 in it. <br>
asemaphore sema@ . .       \ will return 0 593.  The 0 shows the next value is the real value from the semaphore. 593 is the value asemaphore contains now! <br>
asemaphore sema-close .    \ will return 0.  This means this process does not have access to the semaphore anymore but the structure is still in memory! <br>
asemaphore sema-op-exist . \ will return 0.  This means the semaphore called "asemaphore" was opened for use by this process. <br>
asemaphore sema- .         \ will return 0 when it decrements the semaphore as it is blocking. <br>
asemaphore sema-try- .     \ will return 0 when it decrements "asemaphore" or non zero meaning decrement of asemaphore did not happen. <br>
asemaphore sema+ .         \ will return 0 when asemaphore is incremented. <br>
asemaphore sema-delete .   \ will return false if asemaphore was deleted from the system. <br>
