# **Web-Scraping-Cookie-Handler**

Welcome to the Web-Scraping-Cookie-Handler wiki! This repository provides a versatile solution for handling cookie acceptance during web scraping tasks. This wiki serves as a comprehensive guide to help you understand, implement, and contribute to this project.

**Table of Contents**
1. Introduction
2. Usage
3. Installation
4. Functionality
5. Examples
6. License


**Introduction:-**

Web scraping often encounters websites with cookie consent mechanisms. Handling these consents is crucial for seamless automation. Web-Scraping-Cookie-Handler offers a Python solution to address this challenge. It provides a function, handle_cookie_accept_xpath, designed to locate and accept cookie consent buttons using XPath.


**Usage:-**

from CookieXplorer import handle_cookie_accept_xpath

success, xpath = await handle_cookie_accept_xpath(page, accept_cookie_xpath="your_xpath_here", accept_cookie_button=True)


**Installation:-**

pip install CookieXplorer


**Functionality:-**

The handle_cookie_accept_xpath function locates cookie consent button based on specified phrases. It generates an XPath for the button and optionally clicks it using Pyppeteer.


**Prerequisites (minimum versions specified):-**

Python :: 3

asyncio :: 3.4.3

pyppeteer :: 0.2.5


**Contribution:-**

Contributions to Web-Scraping-Cookie-Handler are welcome! Feel free to fork the repository, make your changes, and submit a pull request.


**License:-**

This project is licensed under the [MIT License](https://github.com/amanojha258/Web-Scraping-Cookie-Handler/blob/main/LICENSE).