>fit  
-------------------------------------------------------------------------------  
  Purpose:  
  
              Windows DOS base program.
              Search lines in a text file for one or more patterns.  
              Output is sent to standard out. (fputs)
   
   Usage:  From a C compiled fubar.c
             fit pattern filename integer[e,l] [on,*] [off]  

integer   Represents the number of earlier and later lines to display.
           These are the lines that occur just prior and just after each of
           the lines containing the pattern.  Range for integer is 0 thru 9.
  
             Display zero to nine lines occurring prior to each line containing a pattern.  
             Display zero to nine lines occurring after each line containing a pattern.  
             Display zero to nine lines occurring prior to and after each line containing a pattern.   
 


             fit -1          filename integer[e,l] [on,*] [off]  
             fit -1          filename  
             fit pattern filename not  
