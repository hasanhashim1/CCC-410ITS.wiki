# Log4j (log4shell) CVE-2021-44228

What is log4j: [https://www.youtube.com/watch?v=uyq8yxWO1ls&t=95s](https://www.youtube.com/watch?v=uyq8yxWO1ls&t=95s) , [ttps://www.dynatrace.com/news/blog/what-is-log4shell/](https://www.dynatrace.com/news/blog/what-is-log4shell/)

It is a JAVA hidden open-source library, it is used for the java logging library used to log things from your codes/files.  

java-based applications can log events using log4j Apache software. It is open-source and free to use. Enables logging at runtime.

It is possible for hackers to have control over specific input data such as a threat contact map or a lookup of specific contact data. Malicious input can be created with this tool

A remote code execution vulnerability is present in the software that allows attackers to take advantage of it

Log messages can include lookups. An input containing a JNDI lookup will connect to the server and download the Java code from the server when the information includes the JNDI. Afterward, the code can be executed and the remote code can be created


RMI (Remote Method Invocation): [https://blogs.juniper.net/en-us/threat-research/log4j-vulnerability-attackers-shift-focus-from-ldap-to-rmi#:~:text=RMI%20is%20a%20mechanism%20that,related%20to%20the%20remote%20object](https://blogs.juniper.net/en-us/threat-research/log4j-vulnerability-attackers-shift-focus-from-ldap-to-rmi#:~:text=RMI%20is%20a%20mechanism%20that,related%20to%20the%20remote%20object).

[https://www.javatpoint.com/RMI](https://www.javatpoint.com/RMI)

RMI (Remote Method Invocation) provides a mechanism for creating distributed Java applications. The RMI allows an object to invoke methods on an object running in another JVM.

# Objectives
* Writing a python script to make a web server vulnerable to log4j.
* Writing a script to scan for log4j vulnerability 
* Setting up the environment for testing (two VMs)

# Referneces
* [https://www.youtube.com/watch?v=uyq8yxWO1ls&t=95s](https://www.youtube.com/watch?v=uyq8yxWO1ls&t=95s)
* [https://www.dynatrace.com/news/blog/what-is-log4shell/](https://www.dynatrace.com/news/blog/what-is-log4shell/)
* [https://blogs.juniper.net/en-us/threat-research/log4j-vulnerability-attackers-shift-focus-from-ldap-to-rmi#:~:text=RMI%20is%20a%20mechanism%20that,related%20to%20the%20remote%20object.](https://blogs.juniper.net/en-us/threat-research/log4j-vulnerability-attackers-shift-focus-from-ldap-to-rmi#:~:text=RMI%20is%20a%20mechanism%20that,related%20to%20the%20remote%20object.)
* [https://www.javatpoint.com/RMI](https://www.javatpoint.com/RMI)