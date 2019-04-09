# Infix to Postfix Conversion Algorithm

The expression is read in infix notation which needs to be converted to postfix. This has to maintaine the order of precedence as it effects the outcome of the matching process.
The function that will deal with the translation, will first check the expression that the concatentation operator has been appeneded where needed. 
It simply will check if the character is one of the special characters. If it is, then there is no need for concatenation and the character will become part of the infix expression
If it is not a special character, it then checks if the character to the right of it is a special character as it will not require concatenation.
Otherwise, the dot will be added just after that character and then to the infix expression. 

# The Shunting Yard Algorithm

Once this has all been done, the expression must be converted to postfix notation. This is accomplished by using an algorithm known as The Shunting Yard Algorithm.

**The procedure used is as follows:**

* Expressions are parsed left to right.
* Each time a number or operand is read, we push it to the stack.
* Each time an operator comes up, we pop the required operands from the stack, perform the operations, and push the result back to the stack.
* We are finished when there are no tokens (numbers, operators, or any other mathematical symbol) to read. The 	final number on the stack is the result.

A more psuedocode kind of algorithm for the Shunting Yard...

* `Read in 1 character at a time, we'll call it 'c'`
* `Check if c = '('`
* 	`If c is a '(', add/push c to a stack`
* `Check if c = ')'`
* 	`If c is a ')'`
* 		`Check if the last character added to the stack is a '('`
* 		`While the last character added is not a '('`
* 			`Take the character at the top of the stack and append it to the postfix expression`
* 			`Remove the character from the stack `
* `If c is a special character, ., |, *, ?, +`
* 	`Check the character at the top of the stack and compare the precedence values`
* 	`If c's precedence > the character on the stack, `
* 		`Pop the character off the stack and and append it to the postfix expression `
* 		`Remove the character from the stack`
* 	`Else if c's precedence < the character on the stack,`
* 		`Put c onto the stack`
* `Else`
* 	`Put c on the stack `
* `While the stack is not empty`
* 	`Pop the characters from the stack into the postfix expression`

