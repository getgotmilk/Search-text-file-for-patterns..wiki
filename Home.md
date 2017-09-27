Program:    

                       fubar.exe (C compiled from fubar.c)  

Purpose:  
             Windows DOS base program. (c code)
             Search lines in a text file for one or more patterns.  
             Output is sent to Standard Output (stdout) using fputs.

Environment:  
                   The text file is only read, it is not copied or modified.
                    No other file is created.
                    No other file is accessed.
                    Pattern search is case sensitive WYSIWYG. (what you see is what you get)      

Usage:
             fubar pattern filename integer[e,l] [on,*] [off]  

             integer  
                          Represents the number of earlier and later lines to display that occur 
                          just prior and just after each of the lines containing a pattern match.
                          Range for integer is 0 thru 9, where 0 will only display lines with patterns.
  
             [e,l]  
                      e   Only display earlier lines.
                      l   Only display later lines.

             [on,*]  
                       on  Prefix lines containing pattern with their file line number.
                        *   Prefix lines containing pattern with the * character.

             [off]  
                       Do not seperate breaks in output with a dashed line.

Examples:
                 fubar candy cookbook 0
                 fubar candy cookbook 1
                 fubar candy cookbook 1e
                 fubar candy cookbook 1l
                 fubar "tutti frutti ice cream" cookbook 0

   Usage:  
                 fubar -1 filename integer[e,l] [on,*] [off]  

                            Allows for more than one pattern search.
                            Patterns inputed via Standard Input (stdin) from the keyboard, 
                            or in a premade file with each pattern terminated by a newline.
                            (i.e.) using < (reads the command input from a file)

Example:

                 > fubar -1 cookbook 0
                 >candy
                 >fudge cookies
                 >tutti frutti ice cream
                 >-end- 

                                 User will be prompted for patterns.
                                 Terminate each pattern with a newline.
                                  Do not bracket patterns with quotation marks.
                                  When all patterns are entered, enter -end-.
                                  The -end- can be user defined in the C code.

