Vocab: input(), prompt, int(), modulo operator (%), while loop, quit value, break statement, continue statement    
### Input function
	input function pauses your program and waits for the user to enter some text. Once python receives the user’s input, it stores it in a variable to make it convenient to work with
Input() function takes one argument: the prompt or instructions, that we want to display to the user.
Program waits while the user enters something and presses ENTER.
Response is stored then it prints it
	Example message = input(“Tell me your name: ”), 
			Print(message)
Writing clear prompts
	Make sure to include a clear and easy to follow prompt with exactly what kind of information you want from the user
	When you need to write a prompt that’s longer than one line
		Prompt = “tell me who you are, we can personalize the messages you see”
	Prompt += “\nwhat is your first name? ”
1)	First line stores message in prompt variable
2)	+= operator takes the string stored in prompt and adds the new string 
	Using input() to accept a numerical input
	The input() interprets everything into a string even numbers
	To resolve this issue  use the int() function. It converts a string representation of a number into a numerical value
	This tells python to treat the input as a numerical value.
	
	Example
		Age = input(“How old are you? ”)
		Age = int(age)
	Modulo operator
	% tool working with numerical numbers
	It divides one number by another number and returns the remainder.
	It just tells you what the remainder is not how many times it goes into the number
	When a number is divisible by a number it returns 0
		Example even numbers are all divisible by two so



While-Loops
	For loops takes a collection of items and executes a block of code once for each item
	While loops run as long as or while certain condition is true.
	Example:
	Number = 1				Number is 1	
	While number <- 6:		While number less than 6:
		Print(number)		print number
		Number += 1		After add 1 to previous number
	Results: 1, 2, 3, 4, 5, 6
	When to quit
A program can run as long as the user wants by putting most of the programe inside a while loop.
Define a quite value and then keep it running as long as the user has not entered quite value
		Example: prompt = “\tTell me something, and I will repeat it back to you: ”
			      Promp += “\nEnter ‘quit’ to end the programme. ”
				Message = “ ”
				While message != ‘quit’:
					Message = input(prompt)
					If message != ‘quit’:
						Print(message)
	Using a flag
	Useful when more than one events causes a program to stop running.
	A flag acts a signal to the program to stop. 
	For a program that should run only as long as many conditons are True we define the flag variable that determines whether ot not the entire program is active.
	Programs run while the flag is set to True and stop it when any or several of the events sets the flag to False:
	Break to exit loop
	Break statement is used to exit a while loop without running the remainder of the code in the loop regardless of the results of any conditional test
	It directs the flow of the program 
it executes code that you want it to when you want it to
	Continue in a loop
	Instead of breaking out of the loop without executing the rest of the code. The continue statement to return to the beginning of the code based on the results of conditional test
	Avoiding infinite loops   
	Test every while loop and make sure the loop stops when you expect it to   
	Else press ctrl + C   
While loop with lists and dictionaries    
	Using while loops with lists and dictionaries allows you to collect, store, and organize lots of input to examine and report on later.    
	Using while loops allows you to modify the list
	For loops has trouble keeping track of items in a list in for loops so don’t try to modify lists with for loops.
Moving items from one list to another    
	Code example p.128 -129     
	Removing all instances of specific values from a list    
	Use remove() with while loop to remove all instances of item in a list    
	While ‘cat’ in list:   
		List.remove(‘cat’)   
	Filling dictionary with user loops   
	
### Summary    
How to use the input() function allows users to provde us with their own information in our program.
Working wit text and numerical input
Using while loops to make our program run as long as users want them to
Controlling the flow of a while loop by setting an active flag, break statement, & continue statement.
Using while loops to move item from one list to another, removing all instances of a value from a list, 
How to use while loops with dicitonaries
