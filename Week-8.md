# Ansh 

## Selenium 
1.	What is it?
Selenium is a popular open source tool used to automation the test carried on the web browser. Multiple languages such as java, python etc. can be used to create selenium test scripts. It only allows testing of web applications only. Selenium is widely used for web application testing and automating repetitive tasks in web development. It's an essential tool for ensuring the functionality and reliability of web applications across different browsers and platforms.

2.Various tools available in selenium:
•Selenium remote control (RC): enables the writing of automation test scripts in various languages such as java, c#, python etc., to build complex tests such as reading and writing, email the results etc. It is hardly used today as the web driver offers more powerful features.
•	Selenium grid: it is a proxy server that enables running tests in parallel on several machines. Commands are routed to the remote web browser instances and one server acts as the hub. The hub is responsible for conducting the tests.
•	Selenium IDE: this tool does not require any additional setup but can be added as a plugin on the browser. It records a user’s actions in the browser using existing Selenium commands, with parameters defined by the context of each element. It provides an excellent way to learn Selenium syntax. It’s available for Google Chrome, Mozilla Firefox, and Microsoft Edge.
•	Selenium web driver: WebDriver drives a browser natively, as a user would, either locally or on a remote machine using the Selenium server, marks a leap forward in terms of browser automation. Selenium WebDriver refers to both the language bindings and the implementations of the individual browser controlling code. This is commonly referred to as just WebDriver.

Link: https://www.selenium.dev/documentation/

# Calvin Harvey
## Sign-Up Functionality

This week for my first push I add the functionality for the user to sign up to the app.
The users details will then be added to the Mongo Database and will then allow the user to login using the details they supplied.

## Security Policy

For my second push this week I decided to add our security policy document to the repo. This document outlines the steps and procedures we as a team 
go about solving and resolving any new or existing security vulnerabilities.

# Aaron Bonner
## Performance Testing
When it comes to choosing a tool for performance testing there are many different good JavaScript ones. Apache Jmeter, Gatling, Loadrunner and more. Although Selenium is being used, it is not generally not advised use it for performance testing as it is not optimized for the job and unlikely to get good results.

# Week 8: Automated Documentation - Gareth Craig

Having now spent a week researching into what is the best way to create automated documentation that is versatile and easy for the team to understand, I have come to the conclusion that we should use Sphinx. Sphinx has a functionality for a varying amount of "domains". This means that they can generate documentation from Python, HTML, JavaScript and many other languages either by native design, or with the help if third party extensions. The link below takes you to the docs page where there are loads of information on how to either get started, what domains are supported and how to deploy automatically using their commands, which I will create a GitHub action for in order to automate it.

https://www.sphinx-doc.org/en/master/usage/quickstart.html#setting-up-the-documentation-sources