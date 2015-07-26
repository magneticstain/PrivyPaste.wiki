We would love it if you decided to help contribute to PrivyPaste! Whether it's by fixing/creating bug reports, suggesting ideas, improving documentation - whatever it is you're good at.

# Pull Requests
If you would like to submit a pull request, we only ask that you follow the coding standards:

## Variables
1. Naming convention must use camelCase fomatting.
2. Variable assignments must have surrounding spaces around the assignment operator.
```
    Example:
    $testVar = 'test';
    var testVar = 'test string';
```

## If statements, for loops, while loops, etc
1. Brackets go on the same line as the function declaration if they are CSS or JS. Otherwise, brackets go on their own line (e.g. when creating a PHP script.)
2. There must be no spaces between the statement type and the first left parentheses.
3. There must be a space surrounding all operators in the statement declaration.
4. It is *preferred* that you order inequality operators in logical order (e.g. 0 < $positiveNumber instead of $positiveNumber < 0)
5. Logical operator symbols are *preferred* rather than keywords (|| instead of OR)
```
    Example:
    if(0 < $test && $test < 5)
    {
        // do things
    }
    
    for($i = 1; $i <= 10; $i++)
    {
        // do stuff within loop
    }
```

## Functions
1. Brackets go on the same line as the function declaration if they are CSS or JS. Otherwise, brackets go on their own line (e.g. when creating a PHP script.)
2. Function names must use camelCase formatting.
3. There should be no spacing in between the function name and left parentheses.
4. A space is required after the comma listing each parameter.
5. If there are more than 5-10 parameters, parameters can be moved or split to different lines, with each line of parameters being tabbed at the beginning. 
5a.There should be a line break after the left parentheses and before the right parentheses.
```
    Example:
    public function testFunction($var1, $var2, $var3)
    {
        // do stuff
    }
    
    private function lotsOfParams(
        $var1, $var2, $var3, $var4, $var5, $var6
    )
    {
        // do stuff
    }
```

## Classes
1. Class names must use camelCase formatting.
2. Each class section should be clearly labeled: constructor, setters, getters, and other functions
3. Filename for the class should be the same name as the class name, all lowercase. This is to ensure it works properly with the autoloader.
4. Brackets should be on their own line.
```
    Example:
    class TestClass
    {
        private $var1 = '';
        
        // CONSTRUCTORS
        ......
        
        // SETTERS
        ......
        
        // GETTERS
        ......
        
        // OTHER FUNCTIONS
        ......
    }
```

# Bug Reporting and Responsible Disclosure
## Bugs
If you find a bug with PrivyPaste - let us know! We try to improve PrivyPaste everyday, but we can't catch everything. 
If you would like to let us know about a bug, please submit a bug report using the issue tracker for this project (located to your right). Please try to be as thorough as possible to help speed up remediation.

## Security Issues/Responsible Disclosure
If you find a security vulnerability or general security issue, let us know about that too. You can use the issue tracker for this project (located to your right), or if it is a 
potentially high-severity bug, please let us one of the maintainers of PrivyPaste know via private message. This will give us time to implement a fix and users to patch their installations while still protecting users in the meantime.