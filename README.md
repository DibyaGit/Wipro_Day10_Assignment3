
## Overview
This repository contains the solutions for the Day 10 daily coding assignments for the Wipro NGA .NET Cohort. It encompasses two distinct .NET Core projects designed to build foundational skills in middleware configuration, static file handling, and Razor Pages architecture.

---

## Assignment 1: Building a .NET Core Application with Middleware

### Objective
Develop a basic .NET Core application that uses middleware to handle HTTP requests, serves static files, and applies basic security measures. 

### Features Implemented
* **Middleware Configuration**: Configured a startup class to utilize custom middleware.
* **Request Logging**: Implemented middleware to log incoming request details and response status codes.
* **Global Error Handling**: Added middleware to return a custom error page for unhandled exceptions.
* **Static File Serving**: Configured the application to serve HTML, CSS, and JavaScript files from the `wwwroot` folder.
* **Basic Security Measures**: Enforced HTTPS for serving static files and implemented a Content Security Policy (CSP) to mitigate risks like Cross-Site Scripting (XSS).

---

## Assignment 2: Implementing Razor Pages with Page Models

### Objective
Create a Razor Pages application to demonstrate an understanding of Razor Pages architecture, Razor syntax for server-side code, and the PageModel class.

### Features Implemented
* **Multi-Page Architecture**: Created a Razor Pages application featuring at least two pages: one for displaying a list of items and another for adding a new item.
* **Razor Syntax Integration**: Utilized Razor syntax to mix HTML with server-side code, employing techniques like `foreach` loops to generate dynamic content and handle form submissions.
* **PageModel Utilization**: Implemented a `PageModel` class for each page to handle page logic, data binding, form submissions, and user interactions.
* **Dynamic Data Handling**: Used property binding to manage data, ensuring that the list of items updates dynamically based on user inputs and form handling.

---

## Best Practices Followed
* **Code Quality & Organization**: Maintained clean code following standard folder structures and naming conventions for Razor Pages and middleware.
* **Documentation**: Included comprehensive inline comments explaining the purpose of each middleware component, security measure, and PageModel logic.
* **Testing**: Verified correct logging, static file delivery, dynamic data rendering, and expected user input functionality.
