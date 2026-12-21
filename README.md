# JavascriptNotes

let var and const
like verbal communication format with example 
and example explanation also i wnt the verbal communication format


**Javascript:**
JavaScript is a high-level programming language used to make web pages interactive and dynamic.
HTML is used to create the structure of a webpage, CSS is used to design and style the webpage, and JavaScript is used to add functionality.
But HTML and CSS alone are not enough when we want to implement certain functionalities.
For example, when we click a button, display an alert message, validate a form, or show and hide content, we use JavaScript to perform these kinds of actions.

JavaScript is mainly used for frontend development, but with the help of environments like Node.js, we can also use it for backend development. It is also widely used with frameworks and libraries like React, Angular, and Vue.

We can include JavaScript in HTML in three ways: inline JavaScript, internal JavaScript, and external JavaScript.
Inline JavaScript means we can write JavaScript code directly inside an HTML element using an event attribute.

Internal JavaScript means we can write JavaScript code inside the script tag within the HTML document.We can place the script tag either inside the head section or at the end of the body section. Generally, we place it just before the closing body tag so that the HTML content gets loaded before the JavaScript code executes.

External JavaScript means we can write JavaScript code in a separate file with a .js extension and link that file to our HTML document.

**why we need js?**
We need JavaScript because modern websites are not just used to display information. They also need to respond to user actions.
For example, when we click a button, submit a form, add a product to a cart, or search for something, we need JavaScript to handle those interactions.
JavaScript also helps us communicate with APIs, retrieve data from servers, validate user inputs, and update the user interface without reloading the entire page.
That's why JavaScript plays an important role in modern web development.


**Let var const:**

In JavaScript, var, let, and const are used to declare variables.
There are some differences between them based on scope, redeclaration, and reassignment.

Var is function-scoped. We can redeclare and reassign the same variable.
But sometimes, var can lead to unexpected results because we can accidentally declare the same variable again, and its value can be overwritten.

For example:
var name = "John"; var name = "David"; console.log(name); // David
Here, first, we declare a variable called name and assign the value "John".
Then, we declare the same variable again and assign a new value, which is "David".
Now, when we print the variable, we get "David" as the output because the value has been updated.

Let is block-scoped. We cannot declare the same variable again within the same scope, but we can change its value.
If we try to declare the same variable again within the same scope, JavaScript will throw a SyntaxError.
For example:
let age = 25; age = 30; console.log(age); // 30
Here, first, we declare a variable called age and assign the value 25.
After that, we change its value from 25 to 30.
Now, when we print the variable, we get 30 as the output because we have updated its value.

Const is also block-scoped. Once we declare a variable using const, we cannot declare it again or change its assigned value. Also, we must assign a value at the time of declaration.
For example:
const country = "India"; console.log(country); // India
Here, we declare a variable called country and assign the value "India".

Now, when we print the variable, we get "India" as the output.
But if we try to change its value or declare the same variable again within the same scope, JavaScript will throw an error.

**Function:**

**Promise:**

A Promise in JavaScript is an object that represents the eventual completion or failure of an asynchronous operation.
For example, when you fetch data from an API, the result doesn't arrive immediately. A Promise helps you handle that future result.

A Promise has three states:
1.Pending
 – Operation is still running.
2.Fulfilled
 – Operation completed successfully.
3.Rejected
 – Operation failed.
Example:
const myPromise = new Promise((resolve, reject) => {
    let success = true;

    if (success) {
        // resolve means success
        resolve("Operation successful!");
    } else {
        // reject means failure
        reject("Something went wrong!");
    }
});

myPromise.then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error);
    })
    .finally(() => {
        console.log("Promise completed");
    });


In JavaScript, we have three ways to declare variables: var, let, and const.

All three are used to store data, but they have some differences.

First, var is the traditional way of declaring variables. It is function-scoped, and we can both redeclare and reassign its value.

Next, let was introduced in ES6. It is block-scoped. We can reassign its value, but we cannot redeclare the same variable within the same scope.

Finally, const is also block-scoped. We cannot redeclare or reassign a const variable, and we must initialize it during declaration.

Another important difference is hoisting. All three declarations are hoisted, but var is initialized with undefined, whereas let and const remain in the Temporal Dead Zone until their declarations are executed.

So, in modern JavaScript, we generally use const by default. If we need to change the value, we use let. We usually avoid var in new JavaScript code.

**hoisting:**

Hoisting is a JavaScript mechanism in which variable and function declarations are processed before the code execution. In simple words, JavaScript prepares the declarations before executing the code line by line.

Because of hoisting, we can access certain variables and functions before their actual declaration in the code. However, the behavior is different for var, let, const, and function declarations.

For example, when we declare a variable using var, JavaScript hoists the declaration and initializes it with undefined. But when we use let and const, their declarations are also hoisted, but they remain in the Temporal Dead Zone until initialization. That's why accessing them before initialization throws a ReferenceError.

**TDZ(Temporal Dead Zone):**
A Temporal Dead Zone (TDZ) error is a ReferenceError that occurs when you try to access a variable declared with let, const, or class before its declaration line is executed.

Example:
console.log(count); // ReferenceError: Cannot access 'count' before initialization
let count = 5;

Promise:
In JavaScript, a Promise is an object that represents the eventual completion or failure of an asynchronous operation. We mainly use Promises to handle asynchronous operations like API calls, fetching data from a server, reading files, and performing other tasks that may take some time. A Promise has three states: pending, fulfilled, and rejected. Based on the result of the asynchronous operation, the Promise will either be fulfilled or rejected.

Promise states
A Promise has three states. The first state is Pending, which means the asynchronous operation has not completed yet. At this stage, the Promise is still waiting for the result. The second state is Fulfilled, which means the asynchronous operation has completed successfully, and we get the result through resolve(). The third state is Rejected, which means the asynchronous operation has failed, and we get the error through reject(). Once a Promise is either fulfilled or rejected, its state cannot change again.

For Example:
const myPromise = new Promise((resolve, reject) => {
    let isAvailable = true;

    if (isAvailable) {
        resolve("Product is available");
    } else {
        reject("Product is not available");
    }
});

console.log(myPromise);

myPromise
    .then((result) => {
        console.log("Success:", result);
    })
    .catch((error) => {
        console.log("Error:", error);
    })
    .finally(() => {
        console.log("Promise completed");
    });

Here, first, I'm creating a Promise using the Promise constructor. The Promise constructor takes a callback function with two parameters, resolve and reject. Then, I'm declaring a variable called isAvailable and assigning the value true. After that, I'm checking the condition. Since the condition is true, the resolve() method gets executed, and the Promise moves from the pending state to the fulfilled state.

Next, I'm using the .then() method to receive the successful result. Inside the then callback, I'm printing the success message along with the resolved value. If the Promise gets rejected, the .catch() method will execute and display the error message. Finally, I'm using the .finally() method, which executes whether the Promise is fulfilled or rejected. So, this is how we handle successful and failed asynchronous operations using Promises.

**promise.all**

The Promise.all() method is used when we want to execute multiple Promises and wait for all of them to fulfill.If any one of the Promises gets rejected, the returned the reject Promise as result.

const p1 = Promise.resolve("User data");
const p2 = Promise.resolve("Product data");
const p3 = Promise.resolve("Order data");

Promise.all([p1, p2, p3])
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error);
    });

**promise.race**
The Promise.race() method returns the result of the first Promise that settles, whether it is fulfilled or rejected.

const p1 = new Promise((resolve) => {
    setTimeout(() => resolve("First API"), 2000);
});

const p2 = new Promise((resolve) => {
    setTimeout(() => resolve("Second API"), 1000);
});

Promise.race([p1, p2])
    .then((result) => {
        console.log(result);
    });

**Callback:**
A callback function is a function that is passed as an argument to another function and callback function is executed after the another function has finished executing.

**For Example:**

function greet(name, callback) {
    console.log("Hello " + name);
    callback();
}

function sayWelcome() {
    console.log("Welcome to JavaScript!");
}

greet("John", sayWelcome);

output:
Hello John
Welcome to JavaScript!


**Callback Hell:**
Callback Hell is a situation in JavaScript where multiple callback functions are nested inside one another, making the code difficult to read, understand, and maintain.
It is also called the Pyramid of Doom because the code looks like a pyramid shape.

For Example:

function getUser(callback) {
    setTimeout(() => {
        console.log("User details received");
        callback();
    }, 1000);
}

function getOrders(callback) {
    setTimeout(() => {
        console.log("Orders received");
         callback();
    }, 1000);
}

function getPayment(callback) {
    setTimeout(() => {
        console.log("Payment completed");
        callback();
    }, 1000);
}

getUser(() => {
    getOrders(() => {
        getPayment(() => {
            console.log("Process completed");
        });
    });
});

**Async & await:**

Async and Await are JavaScript keywords used to handle asynchronous operations easily.
They help us write asynchronous code in a simple and readable way, just like synchronous code.
async: Makes a function return a Promise.
await: Waits for a Promise to complete before moving to the next line inside an async function.
In simple words, async is used to declare an asynchronous function, and await is used to wait for the result of a Promise.

const value = new Promise((resolve,reject)=>{
    let isAvail = true;
    if(isAvail){
        resolve('available...')
    }else{
        reject('not avail...')
    }
})

async function check() {
    try{
        const val1= await value;
        console.log('success',val1)
    }
    catch(err){
        console.log('error',err)
    }
}
check()

**Closure:**
In JavaScript, a closure is a function that remembers the variables from its outer function or outer scope, and we can access those variables from the inner function even after the outer function has finished executing.

For Example:
function outerFunction() {
   let count = 0;
   function innerFunction() {
        count++;
        console.log(count);
    }
    return innerFunction;
}

let result = outerFunction();

result();
result();
result();

**Difference between promise and async/await:**

A Promise is an object in JavaScript that represents the eventual completion or failure of an asynchronous operation.
A Promise has three states:

Pending: The operation is still running.
Fulfilled: The operation completed successfully.
Rejected: The operation failed.

**For Example:**
let myPromise = new Promise((resolve, reject) => {
   let success = true;
   if (success) {
       resolve("Data received successfully!");
   } else {
       reject("Something went wrong!");
   }
});

myPromise.then((result) => {
        console.log(result);
    }).catch((error) => {
        console.log(error);
    });

**Async/Await**
 
Async/Await is a modern JavaScript feature used to handle Promises in a simpler and more readable way.
async is used before a function to make it return a Promise.
await is used inside an async function to wait for a Promise to settle and return its fulfilled value or throw its rejection.

For Example:
function getUser() {
    return new Promise((resolve) => {
        resolve("John");
    });
}

async function displayUser() {
    try {
        let name = await getUser();
        console.log(name);
    } catch (error) {
        console.log(error);
    }
}

displayUser();

We use Async/Await because it makes asynchronous code easier to write, read, understand, and maintain.
instead of writing multiple then() methods, I can write the code step by step, which makes it easier to understand.

We prefer Async/Await because it makes asynchronous code more readable and easier to maintain.
But using Async/Await, we can write asynchronous code like normal synchronous code with the help of async and await keywords.
We can also handle errors easily using try and catch blocks.
So, the main reason we prefer Async/Await is better readability, easier error handling, and maintainability.


**Currying **
Currying is a technique in JavaScript where we pass arguments one by one instead of passing all arguments at once. It uses a sequence of nested functions,  Each function returns another function until all the required arguments are received. 

For Example:
function add(a) {
  return function(b) {
    return function(c) {
      return a + b + c;
    };
  };
}
