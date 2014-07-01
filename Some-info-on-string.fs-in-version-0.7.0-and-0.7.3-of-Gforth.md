ok more clarity on this issue. when making a variable for strings and using $! and $@ the string needs to be initialized the first time it is fetched or the string will not be present and cause a memory error. The second issue is if that string variable did contain a string and you want to reuse the variable the old string needs to be freed from memory that was allocated. 

On a string that is first time used do this: 
variable some$
some$ init$ \ $init for versions of gforth > 0.7.3. init$ is used in this project and it does the same as $init. 
On a string that is possibly being reused do this:
some$ $off some$ init$ 
Now i have confirmed on version 0.7.3 and lower for gforth the following: 
variable some$
some$ $@ \ this will cause a memory error 
some$ init$ some$ $@ \ this will work with an empty string returned 
some$ $off some$ $@ \ this will cause a memory error because the $off has freed the memory used for string 
s" string stuff" some$ $! \ will store the string in some$ variable 
some$ init$ some$ $@ \ will now return an empty string but the string that was there is now still on the heap but not accessible and this is a memory leak if done over and over. 
s" string stuff" some$ $! \ again will store the string 
some$ $off some$ init$ some$ $@ \ this will deallocate memory correctly and initialize the string correctly 
I will need to confirm the above on later versions of gforth. 
remember init$ is my own version of $init that is included in later version of gforth but not in versions 0.7.3 and lower. $off, $!, $@ and other words are included in version 0.7.3 and are usable if the above is understood. 
As another note if a string is to be modified look at the following: 
variable some$
s" some string adfdf" some$ $! \ this will store the string 
some$ $@ 5 - some$ $! \ this would seem to work to remove the last 5 char from string but will not work! 
The reason is when you return the string to the stack you have addresses from the heap. Then you want to put a smaller string back into storage but you are using the same variable that is already pointing to the string on the stack now. So when $! does the storage it reallocates memory on the heap and moves the string from the stack but before it does that it frees the detected memory that is already in the string variable some$. So in essence the string on the stack that is on the heap gets clobbered before it gets copied back to the new allocated heap. To solve this use the following: 
variable some$ 
s" some string adfdf" some$ $! \ this will store the string 
some$ dup $@len 5 - 5 $del \ this will remove the last 5 char from the string properly 
some$ dup $@len 5 - swap $!len \ this will also have the same affect as above method but is faster i think because $del uses $!len to do its job so if you do it directly there are less steps
` 8 some$ $!len ' \ this would return a string of the first 8 char from some$ but have no memory leaks so you can use that is you know the total amount of the first part of the string you need! 