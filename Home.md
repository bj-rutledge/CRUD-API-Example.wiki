# CRUD API Example Project Wiki

## Overview

Welcome to the wiki for the CRUD API Example project! This resource is designed to help us document our project's structure, guidelines, and important information.

I started this project because I wanted to create something that represented my skills as a developer as I searched for a job and that others would find it a useful resource when creating their own APIs. A major skill of any developer is being able to work with others, so I have opened this source up for contribution. My idea here is, it will also give other developers an opportunity to showcase their skills and ability to work on team projects. It's a win-win! So, if you are a developer who is looking to showcase your skills, please, feel free to contribute to this simple project. 

## Goal: 
My goal here is to create a simple CRUD API Example. *Simple* doesn't mean easy here. We are creating a robust API that tackles a couple of real-world challenges. This API is meant to simulate the workflow of storing, retrieving, and manipulating data for a simple Point of Sale system (POS). That means it needs to have the ability to handle multiple data across multiple intersections. The primary objective in this data handling is efficiency. Therefore, much thought must go into weighing the costs and benefits of any strategy in the design of the data access layer (DAL). 

## Coding Standards

We believe in maintaining a high standard of code quality to ensure the project's maintainability and readability. Please adhere to the following coding standards when contributing to this project:

1. **File Creation:** When creating a new file, ensure you add the following information at the beginning of the file:

```javascript 
/**Created by [YourName]
 * yyyy-mm-dd
 */
```

2. **Naming Conventions:** Use descriptive and meaningful names for variables, functions, and classes. This project uses `camelCase` for variables, objects, methods, and properties, `PasquelCase` for classes, and `MACRO_CASE` for class constant properties:
```Javascropt 
const myNumber = 22; 
const myValue = MyClass.CONSTANT_VALUE; 
```

3. **Comments:** Include comments to explain complex logic or any non-obvious code. Use clear and concise language in your comments. Comments should be a guide for others to understand your code.

4. **Indentation:** Use consistent indentation to improve code readability. For this project, we are using 3 spaces for indenting. 

5. **Consistency:** Stick to a consistent coding style throughout the project. If you're working in a team, ensure everyone follows the same style to maintain uniformity.

6. **Error Handling:** Always handle errors gracefully. Use try-catch blocks when appropriate to prevent unhandled exceptions.

7. **Unit Testing:** Write unit tests for your code to ensure it functions as expected. Follow test-driven development (TDD) principles when applicable. In this project, we are using Jest for testing. 

8. **Readability:** As this project is meant to be an example of a CRUD API, code readability is important. Code should be self documenting when possible. If not, then document code with clear comments describing the logic. 

9. **Variable Declaration:** When defining variables we avoid the use of `var` unless we have a need for that variable to be hoisted. Use instead block scope keywords: `const` & `let`. If using `var` provide a comment as to the reasoning. 

10. **Function Declaration:** Declaring functions use either `arrow functions` or the `function` keyword. 
11. **Objects:** The general rule of thumb is: if the same `object` is built multiple times, it might be better to build a `class`. 


## How to Contribute
If you would like to contribute, feel free to go through open issues. If you see something that you would like to take on, feel free to drop a comment to start a discussion about it. I check this repo most days. Also, feel free to create a fork and tackle the issue on your own. If a PR is received and passes code review, the changes will be merged. 

If you review the code and have an idea about something that you would like to contribute that is not a currently listed `Issues`, you are welcome to create an issue; however, my preference is that you start a conversation in the `Ideas` section of the `Discussions` tab. 


## Wiki Guidelines

1. **Contribution:** Feel free to contribute to this wiki by adding relevant project documentation, guidelines, or any other useful information. Use a clear and organized structure when adding new content.

2. **Updates:** Keep the wiki up to date with any changes in project structure, coding standards, or best practices.

3. **Organization:** Use headers, bullet points, and tables to maintain a clean and organized structure within the wiki pages.

