# JavascriptNotes

let var and const
like verbal communication format with example 
and example explanation also i wnt the verbal communication format


**Javascript:**
JavaScript is a programming language that is mainly used to make websites interactive and dynamic.

Before understanding JavaScript, let me explain HTML and CSS.

HTML is used to create the structure of a website, and CSS is used to design and style that structure.

But HTML and CSS alone are not enough when we want to implement some functionality.

For example, imagine we have a login page with a username field, password field, and login button.

Using HTML, we can create all these elements, and using CSS, we can make them look attractive.

But when a user clicks the login button, we need some logic to validate the username and password, display error messages, and perform actions based on the user's input.

This is where JavaScript comes into the picture.

JavaScript helps us handle user interactions, validate forms, perform calculations, call APIs, update website content dynamically, and many more things.

So, simply saying, HTML provides the structure, CSS provides the design, and JavaScript provides the functionality of a website.

**why we need js?**
We need JavaScript because modern websites are not just used to display information. They also need to respond to user actions.
For example, when we click a button, submit a form, add a product to a cart, or search for something, we need JavaScript to handle those interactions.
JavaScript also helps us communicate with APIs, retrieve data from servers, validate user inputs, and update the user interface without reloading the entire page.
That's why JavaScript plays an important role in modern web development.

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
