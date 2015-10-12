# Strings

    'string'.charAt(0) //returns the character at a the specified index
    // -> 's'


    'string'.charCodeAt(0) //Returns a number indicating the Unicode value of the character at the given index.
    // -> 115   's' has a unicode value of 115


    'a'.concat('b') //Combines the text of two strings and returns a new string.
    // ab 


    'strings'.indexOf('s') //Returns the index within the String of the first occurrence of the specified value, or -1 if not found.
    // -> 0
    'strings'.indexOf('s', 1) //second parameter is optional and indicates where to start search from
    // -> 6  
    'strings'.indexOf('a')
    // -> -1

    'strings'.lastIndexOf('s') //Returns the index within the String of the last occurrence of the specified value, or -1 if not found.
    // -> 6
    'strings'.lastIndexOf('i', 2)
    // -> -1  since it starts counting backwards at index of 2 or 'r' 




Much of the language taken from [tutorialspoint](http://www.tutorialspoint.com/javascript/javascript_builtin_functions.htm)
