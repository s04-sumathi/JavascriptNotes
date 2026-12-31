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
For example, if I create a button and write an onclick event directly inside that button, when the user clicks it, the JavaScript code will execute.

Internal JavaScript means we can write JavaScript code inside the script tag within the HTML document.We can place the script tag either inside the head section or at the end of the body section. Generally, we place it just before the closing body tag so that the HTML content gets loaded before the JavaScript code executes.

External JavaScript means we can write JavaScript code in a separate file with a .js extension and link that file to our HTML document.
we can place the script tag in both the head and body sections. If we place it inside the head, we can use the defer attribute to execute JavaScript after HTML parsing is completed. Alternatively, we can place the script tag at the end of the body so that HTML elements are loaded before JavaScript execution. Both methods are valid.Sometimes, if JavaScript tries to access an HTML element that has not been created yet, it may return null and cause an error.

**why we need js?**
We need JavaScript because modern websites are not just used to display information. They also need to respond to user actions.
For example, when we click a button, submit a form, add a product to a cart, or search for something, we need JavaScript to handle those interactions.
JavaScript also helps us communicate with APIs, retrieve data from servers, validate user inputs, and update the user interface without reloading the entire page.
That's why JavaScript plays an important role in modern web development.

**primitive & Non primitive:**
In JavaScript, data types are mainly divided into two categories: primitive and non-primitive data types.
Primitive data types are the basic data types that store a single value. They are immutable, which means we cannot change the original value. Examples are String, Number, Boolean, Undefined, Null, BigInt, and Symbol.

Ex:
let a = 10;
let b = a;

b = 20;

console.log(a); // 10
console.log(b); // 20

Non-primitive data types are used to store complex data or collections of values. They are mutable, which means we can modify their contents. Examples are Objects, Arrays, and Functions.
The main difference is that primitive values are copied by value, whereas non-primitive variables copy the reference to the same object.

Ex:
let obj1 = {
    name: "John"
};

let obj2 = obj1;
obj2.name = "Peter";
console.log(obj1.name); // Peter
console.log(obj2.name); // Peter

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
In JavaScript, a Promise is an object that represents the eventual completion or failure of an asynchronous operation. We mainly use Promises to handle asynchronous operations without blocking the execution of the remaining code. like API calls, fetching data from a server, reading files, and performing other tasks that may take some time. 
A Promise has three states: pending, fulfilled, and rejected. Based on the result of the asynchronous operation, the Promise will either be fulfilled or rejected.

Promise states
A Promise has three states. 
The first state is Pending(initial state), which means the asynchronous operation has not completed yet. At this stage, the Promise is still waiting for the result. 
The second state is Fulfilled, which means the asynchronous operation has completed successfully, and we get the result through resolve(). 
The third state is Rejected, which means the asynchronous operation has failed, and we get the error through reject(). Once a Promise is either fulfilled or rejected, its state cannot change again.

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

**why we need promise**

We use Promises in JavaScript to handle asynchronous operations like API calls, fetching data from a server, timers, and database operations.
Before Promises, developers commonly used callbacks to handle asynchronous operations. When multiple asynchronous operations were nested inside one another, it could lead to callback hell, making the code difficult to read, maintain, and debug.
Promises solve this problem by providing a cleaner way to handle asynchronous operations using then(), catch(), and finally().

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
Async: async is used before a function and Makes a function return a Promise.
await: await is used inside an async function to Waits for a Promise to complete before moving to the next line inside an async function.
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

**why we go for that async/await:**

Initially, we can handle asynchronous operations using callbacks and Promises. But sometimes, the code becomes difficult to read and maintain.
To overcome this problem, we use async/await because it makes the code cleaner, simpler, and easier to understand.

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
It allows us to write asynchronous code that looks and behaves like synchronous code.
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


**Currying**
Currying is a technique in JavaScript where we pass arguments one by one instead of passing all arguments at once. It uses a sequence of nested functions, Each function returns another function until all the required arguments are received. 

For Example:
function add(a) {
  return function(b) {
    return function(c) {
      return a + b + c;
    };
  };
}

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

**Coercion**
Type coercion in JavaScript means converting one data type into another data type. JavaScript is a dynamically typed language, so sometimes it automatically converts a value from one type to another when performing operations. This is called implicit type coercion.

We can also manually convert one data type into another using methods like Number(), String(), and Boolean(). This is called explicit type conversion or type casting.

For example, when we add a number and a string using the plus operator, JavaScript converts the number into a string and combines both values. But when we use the minus operator, JavaScript generally converts the string into a number and performs subtraction.

For Example:
let a = 10;
let b = "20";

console.log(a + b);
console.log(a - b);
console.log(a * b);
console.log(a / b);


Array:
In JavaScript, an array is the collection of Heterogeneous elements we can store the values of different data types or used to store multiple values inside a single variable.
Array elements are ordered based on their index. The first element is at index 0, the second at index 1, and so on.
JavaScript provides several built-in array methods to perform operations like adding elements, removing elements, searching, filtering, sorting, and transforming data.

Some commonly used array methods are push(), pop(), shift(), unshift(), map(), filter(), reduce(), forEach(), find(), includes(), slice(), and splice().
**push()**
Definition: The push() method is used to add one or more elements at the end of an array. It modifies the original array.

Ex:
let fruits = ["Apple", "Mango"];
fruits.push("Orange");
console.log(fruits);

In this example, first, I created an array called fruits containing Apple and Mango. Then, I'm using the push() method to add Orange at the end of the array. Finally, when I print the array, it displays Apple, Mango, and Orange. The push() method modifies the original array and returns the new length of the array.

**pop()**
Definition: The pop() method removes the last element from an array. It modifies the original array and returns the removed element.

Ex:
let fruits = ['apple','orange','mango'];

let result = fruits.pop();
console.log(result);
console.log(fruits);

In this example, I created an array containing three fruits. Then, I'm using the pop() method to remove the last element from the array. The removed element is Orange, so it gets stored in the result variable. Finally, when I print result, it displays Orange, and when I print the original array, it contains only Apple and Mango.

**shift()**
Definition: The shift() method removes the first element from an array and returns the removed element.

Ex:
let numbers = [10, 20, 30, 40];
let result = numbers.shift();
console.log(result);
console.log(numbers);

In this example, I created an array containing four numbers. Then, I'm using the shift() method to remove the first element, which is 10. The removed value gets stored in the result variable. So, the output of result is 10, and the remaining array contains 20, 30, and 40.

**unshift()**
Definition: The unshift() method adds one or more elements at the beginning of an array.

Ex:
let numbers = [20, 30, 40];
numbers.unshift(10);
console.log(numbers);

In this example, I created an array containing 20, 30, and 40. Then, I'm using the unshift() method to add 10 at the beginning of the array. Finally, the output displays 10, 20, 30, and 40.
**map:**
Definition: The map() method is used to iterate over an array and create a new array by applying a function to each element. It does not modify the original array when used normally.


**Set:**
"Set is a built-in JavaScript object used to store unique values. It does not allow duplicate values. It can store both primitive and non-primitive values. We can use methods like add, delete, has and clear to perform operations on a Set."

**WeakSet**
WeakSet is also a built-in JavaScript object, but it stores only objects as weak references. Unlike Set, it does not prevent objects from being garbage collected when they are no longer strongly referenced. It does not support iteration or the size property. We can use add, delete and has methods."

**difference between Set and WeakSet**

The main difference is that Set can store both primitive and non-primitive values, whereas WeakSet can store only objects. Set is iterable, but WeakSet is not iterable. Also, WeakSet uses weak references, which allow garbage collection of otherwise unreachable objects.

**garbage collection**
In JavaScript, garbage collection is an automatic memory management process. It identifies objects that are no longer reachable and removes them from memory.
For example, WeakSet stores objects using weak references. So, even if an object is added to a WeakSet, it does not keep that object alive.
If there are no other strong references to that object, JavaScript can automatically remove it from memory through garbage collection.
This is the main advantage of WeakSet because it helps avoid keeping unnecessary objects in memory.

**Shallow Copy:**
Shallow copy means creating a new object and copying the properties of the original object into it.
But if the object contains nested objects or arrays, only their references are copied, not the actual nested values.
So, if we modify a nested object in the copied object, it will also affect the original object.

**For Ex:**
const original = {
    name: "John",
    address: {
        city: "Chennai"
    }
};

const copy = { ...original };

copy.name = "David";
copy.address.city = "Madurai";

console.log(original);
console.log(copy);

**Deep Copy:**
Deep copy means creating a completely independent copy of an object, including all its nested objects and arrays.
If we modify any property in the copied object, it will not affect the original object.
structuredClone() to create a deep copy of the original object.

**For Ex:**
const original = {
    name: "John",
    address: {
        city: "Chennai"
    }
};

const copy = structuredClone(original);

copy.name = "David";
copy.address.city = "Madurai";

console.log(original);
console.log(copy);

Shallow copy and deep copy are two ways of copying objects in JavaScript.
In shallow copy, a new object is created, but nested objects share the same memory reference with the original object. So, changes in nested properties will affect the original object.
For example, we can use the spread operator or Object.assign() to create a shallow copy.
Whereas in deep copy, a completely independent copy is created, including nested objects and arrays. So, changes in the copied object will not affect the original object.
For example, we can use structuredClone() to create a deep copy.
So, the main difference is that shallow copy shares nested references, whereas deep copy creates independent nested copies.

**Shallow copy** means creating a new object by copying the properties of an existing object. However, if the object contains nested objects, only their references are copied, not the actual nested objects. So, changes to nested objects in the copied object will also affect the original object.

**For Ex:**
const user1 = {
    name: "John",
    address: {
        city: "Chennai"
    }
};

const user2 = { ...user1 };

user2.name = "David";
user2.address.city = "Madurai";

console.log(user1.name);
console.log(user1.address.city);

**Deep Copy:**

Deep copy means creating a completely independent copy of an existing object, including all its nested objects. In this case, changes made to the copied object will not affect the original object.

const user1 = {
    name: "John",
    address: {
        city: "Chennai"
    }
};

const user2 = structuredClone(user1);

user2.name = "David";
user2.address.city = "Madurai";

console.log(user1.name);
console.log(user1.address.city);

console.log(user2.name);
console.log(user2.address.city);

**Truthy values** are values that are considered true when evaluated in a Boolean context. In JavaScript, when we use these values inside an if condition, the condition will execute.
Non-zero numbers: 42, -1, 3.14
Non-empty strings: "hello", "0", " "
Objects and arrays: {}, []
Functions: function() {}
Dates: new Date()
Symbols: Symbol()
BigInt values other than 0n: 10n

Falsy values are values that are considered false when evaluated in a Boolean context. When we use these values inside an if condition, the condition will not execute the if block.
false
0 (and -0)
0n (BigInt zero)
"" (empty string)
null
undefined
NaN

**Object.freeze():**
Object.freeze() is a built-in JavaScript method used to make an object immutable at the top level. Once an object is frozen, we cannot add new properties, delete existing properties, or modify existing property values.

For Ex:
const user = {
    name: "John",
    age: 25
};

Object.freeze(user);

// Trying to modify
user.name = "David";

// Trying to add
user.email = "john@gmail.com";

// Trying to delete
delete user.age;

console.log(user);

Here, I have created a user object with two properties. I used Object.freeze() to freeze the object.
After freezing, I tried to modify an existing property, add a new property, and delete an existing property.
But none of these operations change the object because Object.freeze() prevents adding, deleting, and modifying properties.

**Object.seal():**
Object.seal() is a built-in JavaScript method used to prevent adding new properties and deleting existing properties from an object. However, we can still modify the values of existing properties.
For Ex:
const user = {
    name: "John",
    age: 25
};

Object.seal(user);

// Modify existing property
user.name = "David";

// Try to add new property
user.email = "john@gmail.com";

// Try to delete existing property
delete user.age;
console.log(user);

Here, I have created a user object and applied Object.seal().
After sealing the object, I can modify existing property values. But I cannot add new properties or delete existing properties.
So, Object.seal() allows modification but prevents adding and deleting properties.

Both Object.freeze() and Object.seal() are built-in JavaScript methods used to restrict modifications to an object.
Object.freeze() completely prevents adding new properties, deleting existing properties, and modifying existing property values.
Whereas Object.seal() prevents adding and deleting properties, but it allows us to modify existing property values.
One more important point is that both methods perform shallow operations, not deep operations.

**Call by value:**
Call by Value means passing a copy of a value to a function. When we modify the parameter inside the function, it will not affect the original variable.

**For Ex:**
let a = 10;

function updateValue(x) {
    x = 20;
}

updateValue(a);
console.log(a);

**Call by reference:**
Call by Reference means accessing an object through a reference. When we modify the object's properties inside a function, those changes will affect the original object because both variables refer to the same object.

**For Example:**

let user = {
    name: "John",
    age: 25
};

function updateUser(obj) {
    obj.name = "David";
}

updateUser(user);

Here, I have created a user object with name and age properties.
When I pass the user object to the updateUser function, the parameter obj gets a copy of the reference to the same object.

When I modify the name property using obj, the original user object is also affected because both references point to the same object.

console.log(user);

**Rest**
Rest is used when defining functions or destructuring data to gather "the rest" of the items into a single variable. It must always be the last element in a parameter list or destructuring pattern.
