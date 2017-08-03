### Assertions

We have created a standard function that checks to make sure a given statement is true and, if not, throws an error with a specified message.

All assert messages should state the current state of things if an error is thrown.

##### Example:
If a variable x must be greater than or equal to variable y, then the assert should be styled as follows:

`assert(x >= y, 'x is less than y');`