# CRUD API Example Project Wiki

## Overview

Welcome to the wiki for the CRUD API Example project! This resource is designed to help us document our project's structure, guidelines, and important information.

## Coding Standards

We believe in maintaining a high standard of code quality to ensure the project's maintainability and readability. Please adhere to the following coding standards when contributing to this project:

1. **File Creation:** When creating a new file, ensure you add the following information at the beginning of the file:

```javascript 
/**Created by [YourName]
 * yyyy-mm-dd
 */
```

## Coding Standards

We believe in maintaining a high standard of code quality to ensure the project's maintainability and readability. Please adhere to the following coding standards when contributing to this project:

1. **Naming Conventions:** Use descriptive and meaningful names for variables, functions, and classes. Follow the naming conventions for the language you are using (e.g., camelCase for JavaScript, PascalCase for C#).

2. **Comments:** Include comments to explain complex logic or any non-obvious code. Use clear and concise language in your comments. Comments should be a guide for others to understand your code.

3. **Indentation:** Use consistent indentation to improve code readability. For this project, we are using 3 spaces for indenting. 

4. **Consistency:** Stick to a consistent coding style throughout the project. If you're working in a team, ensure everyone follows the same style to maintain uniformity.

5. **Error Handling:** Always handle errors gracefully. Use try-catch blocks when appropriate to prevent unhandled exceptions.

6. **Unit Testing:** Write unit tests for your code to ensure it functions as expected. Follow test-driven development (TDD) principles when applicable. In this project, we are using Jest for testing. 

7. **Readability:** As this project is meant to be an example of a CRUD API, code readability is important. Code should be self documenting when possible. If not, then document code with clear comments describing the logic. 

8. **Case:** This project uses `camelCase` for variables, objects, methods, and properties, `PasquelCase` for classes, and `MACRO_CASE` for class constant properties:
```Javascropt 
const myNumber = 22; 
const myValue = MyClass.CONSTANT_VALUE; 
```
9. **Variable Declaration:** When defining variablees we avoide the use of `var` unless we have a need for that variable to be hoisted. Use instead block scope keywords: `const` & `let`. If using `var` provide a comment as to the reasoning. 

10. **Function Declaration:** Declaring functions use either `arrow functions` or the `function` keyword. 
11. **Objects:** The general rule of thumb is: if the same `object` is built multiple times, it might be better to build a `class`. 
## Wiki Guidelines

1. **Contribution:** Feel free to contribute to this wiki by adding relevant project documentation, guidelines, or any other useful information. Use a clear and organized structure when adding new content.

2. **Updates:** Keep the wiki up to date with any changes in project structure, coding standards, or best practices.

3. **Organization:** Use headers, bullet points, and tables to maintain a clean and organized structure within the wiki pages.
