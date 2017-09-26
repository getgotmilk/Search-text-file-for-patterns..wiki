>fit  
-------------------------------------------------------------------------------  
  Purpose:  

              Search a file for one or more patterns.  
              Send output to standard out using fputs.
   
Options:  
  
             Display zero to nine lines occurring prior to each line containing a pattern.  
             Display zero to nine lines occurring after each line containing a pattern.  
             Display zero to nine lines occurring prior to and after each line containing a pattern.   
 
   Usage:  From a C compiled fit.c

             fit pattern filename integer[e,l] [on,*] [off]  
             fit -1          filename integer[e,l] [on,*] [off]  
             fit -1          filename  
             fit pattern filename not  
