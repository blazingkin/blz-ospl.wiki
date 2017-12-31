blz offers a variety of operators that allow you to concisely state simple operations.

They are evaluated in order of their precedence, with highest precedence being evaluated first.

|Operator|Operator Name|Precedence|Return Type|Description|Syntax Example|
|--------|-------------|----------|-----------|-----------|--------------|
|++|Increment|1|Numeric|Adds 1 to an existing variable|count++|
|--|Decrement|1|Numeric|Subtracts 1 from an existing variable|count--|
|%|Modulus|2|Numeric|Returns the remainder of a division| 4 % 3 (Result is 1)|
|.|Dot Operator|2|Any|Returns a property of an object|ball.color|
|*|Multiplication|3|Numeric|Multiplies two numbers| 2 * 9 |
|/|Division|3|Numeric|Divides two numbers| 4 / 3  (Returns the rational number 4/3)|
|-|Subtraction|3|Numeric|Subtracts one number from another| 4 - 2 |
|+|Addition|4|Numeric|Adds two numbers| 2 + 4 |
|+|String Concatenation|4|String|Concatenates two strings| "Hello " + "world!" (Returns "Hello world!")|
|**|Exponentiation|5|Numeric|Puts one number to the power of another| 3 ** 2 (Returns 9)|
|__|Logarithm|5|Numeric|Takes the logarithm of a number, using the second number as the base| 100 __ 10 (returns 2)|
|,|Comma Delimit|6|N/A|Used to separate parameters or elements in a list| [1,2,3] or func(a,b,c)|
|<|Less Than|7|Boolean|Checks if one number is less than the other | 2 < 4 |
|>|Greater Than|7|Boolean|Checks if one number is greater than the other | 2 > 4 |
|==|Equivalence|7|Boolean|Checks if one argument is equal to the other| "hi" == "hi"|
|!=|Non-Equivalence|7|Boolean|Checks if one argument is not equal to the other| 2  != 4 |
|~=|Approximate Equivalence|7|Boolean|Checks if two numbers are equal within 10^-8 | {pi} ~= 3.141592653 |
|>=|Greater Than Or Equal|8|Boolean|Checks if one number is greater than or equal to the other | 2 >= 4 |
|<=|Less Than Or Equal|8|Boolean|Checks if one number is less than or equal to the other | 2 <= 4 |
|=|Assignment|9|Any|Binds a variable|number = 2|
|;|Expression Delimit|20|N/A|Separates statements of a for loop| i=0; i < 20; i++|
|function(args)|Function Call|10000|Any|Calls a function| func(a, b, c) |
|(expression)|Ordering|10000|Any|Specifies operation ordering | (1 + 3) * (4 + 5) |
|array[i]|Array Lookup|10000|Any|Looks up an element in an array | ([0,1,2])[1] (Returns 1|
|[1,2,3]|Array Literal|10000|Array|Declares an array by listing its elements| [1,3,5,7,9]|
|{env}|Environment Variable Lookup|100000|Any|Looks up an environment variable or a [blz environment variable](https://github.com/blazingkin/blz-ospl/wiki/Environment-Variables) | {blz.version} |