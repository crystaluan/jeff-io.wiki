The JeffIO API will be comprised of two files: jeffio.c and jeffio.h.

Both the header file and the source code file will have headers in the following format:

## File Headers
```
/*
*    Purpose: <purpose of file>
*    Date: <date of last commit>
*    Authors: <list of all group members>
*    Functions: <list of functions>
*    <link to JeffIO documentation wiki here>
*/
```


## Function Headers
All functions will have a header in this format:

```
/*
*    Purpose: <purpose of function>
*    Date: <date of last commit>
*    Authors: <list of all group members>
*    Parameters: <parameter list (name and type>
*    Return value: <return value name and type>
*    Algorithm: <only include if function is particularly complicated>
*/
```


## Miscellaneous
For in-line code comments, comment any time it isn't immediately obvious what a block of code does (especially at conditions and loops). If you're not sure, ask someone else to review your code! :)

In jeffio.h, we should define macros for all constants (addresses, etc). We want to minimize the amount of in-line comments we need and make our code as readable as possible!