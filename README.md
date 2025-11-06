# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response

According to MDN, a function is “a reusable block of code designed to perform a particular task.” Functions allow programmers to organize code into logical, manageable pieces that can be executed whenever needed.

You can think of a function like a kitchen appliance—for example, a blender. You put ingredients (inputs) into the blender, press a button (call the function), and it performs a job (the code runs) to give you a smoothie (the output or return value). You can reuse the blender as many times as you want with different ingredients, just like you can call the same function with different inputs.

Check out this example:

```js
// Arrow function that multiplies two numbers
const multiply = (x, y) => {
  return x * y;
};

// Function call
console.log(multiply(4, 5)); // Output: 20
```

	-   const addNumbers = (a, b) => { ... } defines an arrow function named addNumbers.
	-	(a, b) are the parameters — placeholders for the values that will be passed in when the function is called.
	-	The { ... } is the code block, which contains the instructions the function will execute.
	-	Inside the block, the return statement sends back the result of a + b to wherever the function was called.
	-	Finally, addNumbers(5, 3) calls (or invokes) the function, giving it the actual values 5 and 3 to process.

So, just like pressing the “blend” button makes your smoothie, calling addNumbers(5, 3) makes your function run and produce a result!
