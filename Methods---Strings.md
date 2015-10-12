# Strings

- charAt()
- charCodeAt()
- concat()
- indexOf()
- lastIndexOf()
- localeCompare()
- length()
- match()
- replace()
- search()
- slice()
- split()
- substr()
- substring()
- toLowerCase()
- toString()
- toUpperCase()
- valueOf()

<br/><br/><pre><code>
    
    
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


    'c'.localCompare('a') //Returns an integer indicating whether the referenceStr comes before, after or is equivalent to the compareStr.
    // -> 2  
    'a'.localCompare('c')
    // -> -2
   

    'string'.length //Returns the length of the string.
    // -> 6


    'string'.match(regexp) //Used to match a regular expression against a string.
    var str = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz';
    var regexp = /[A-E]/gi;
    var matches_array = str.match(regexp);

    console.log(matches_array);
    // ['A', 'B', 'C', 'D', 'E', 'a', 'b', 'c', 'd', 'e']
  

    str.replace(regexp, newSubStr||function)
    var re = /apples/gi; //the 'g' stands for global and replaces ALL instances of the regex
    var str = 'Apples are round, and apples are juicy.';
    var newstr = str.replace(re, 'oranges');
    console.log(newstr);  // oranges are round, and oranges are juicy.
    //More parameters and use cases found here https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace

    
    'abc'.repeat(2) //constructs new string with specified amnt of copies 
    // -> 'abcabc'
    

    str.search(regexp) //searched string for regexp. If successful returns index of first match else -1


    str.slice(begin slice [,end slice])
    var str1 = 'The morning is upon us.';
    var str2 = str1.slice(4, -2);
    // -> morning is upon u   (cut four from front two from back)
    // str1.slice(-3); -> returns 'us.'

    
    split()
    substr()
    substring()
    toLowerCase()
    toString()
    toUpperCase()
    valueOf()
    

</code></pre>


Much of the language and examples taken from [tutorialspoint](http://www.tutorialspoint.com/javascript/javascript_builtin_functions.htm) and [Mozilla (MDN)](https://developer.mozilla.org/en-US/)
