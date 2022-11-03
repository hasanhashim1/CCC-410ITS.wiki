# Design Project 2: text4shell
Here I will be forcing on text4shell vulnerability. this project will focus on hacking the vulnerable box and explaining the process behind it.

# Project Information
* [Project Milestone](https://github.com/hasanhashim1/CCC-410ITS/milestone/1)
* [Project Kanban](https://github.com/users/hasanhashim1/projects/3/views/1)
* [Project 2 Documentation and Demo](https://github.com/hasanhashim1/CCC-410ITS/wiki/Design-Project-2-Demonstration)

# tasks for Week 1 to Week 3
* research more about text4shell
* Case Study
* Searching for tools that help scan for text4shell vulnerability
* Building a Demo
* Meeting with my instructor 


# Research:
There are similarities between Text4Shell and Log4Shell because both are remote code execution vulnerabilities. In contrast, Log4Shell is far more likely to become widespread than Text4Shell. The reason for this is that Log4Shell happened in a method that was supposed to consume data, which was supposed to be trustworthy. Using Text4Shell requires developers to write their own safeguards since it has been designed to implement string interpolation.


This Java library provides many utilities for working with strings, including Text4Shell, which impacts Apache Commons Text. Users can substitute text with others using Apache Commons Text's string substitution feature. An interpolator is a commonly used method of creating strings dynamically using values. These interpolators are available as part of Apache Commons Text by default.

Several default interpolators in Apache Commons Text versions 1.5 through 1.9 are vulnerable to Text4Shell. Developers should be aware of the threats posed by string interpolation in applications.

# Reflection:
I had a hard time setting up the script to apply the text4shell vulnerability. Other than that it is fun and I'm sure I will learn a lot of stuff about vulnerabilities.


















