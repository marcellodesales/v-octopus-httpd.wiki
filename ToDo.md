
# Introduction 

All the features to be developed must be described here. Before striking them, make sure to describe which revision on the trunk the feature was "Feature Complete".

# Document Root 

The core functionality which is necessary for the Web server.

 * Handling ASCII related requests
  * (r20) ~~Requests to text/ANY content type, from html, txt, or anything text;~~   
  * (r33) ~~Requests to Unknown content type, which is treated as ASCII contents~~
  
 * Handling Binary related requests
  * (yXX) Requests to any file which mime type doesn't match text/ANY pattern. Unknown files, either binary or text-based, are treated as ASCII;
 
 * Handling Directories
  * (r31) ~~Handing requests to directories without Document Index file~~
  * (r31) ~~Configuration of DocumentIndex handing from httpd.conf~~
  * (yXX) Implementation of the Fancy Indexing for directory listing, including images and sorting by mechanisms

## Server Side Includes 

Implementation and support...
 
## Authentication 

The authentication mechanisms, based on different methods:

 * (yXX) .htaccess: verification of the access based on directory permissions
 * (yXX) Module to check permissions on a database through JDBC
 * 

## Proxy Servers 

## Caching Validation 

Implementation of cache verification and handling for Proxy servers, etc.

## CGI Scripting 

Execution of any CGI related code through the implementation of modules

 * (yXX) Support for the execution of process-based CGI execution mechanisms
 * (yXX) Implementation of Python Execution Handlers
 * (yXX) Implementation of Ruby Execution Handlers
 * (yXX) Implementation of Perl Execution Handlers

## Loggin Capabilities 
 * (yXX) Access Log: Web Server Access Log, based on Log4J pattern configuration included on httpd.conf

```
marmot.usc.edu - - [17/Feb/1999:23:21:09 -0800] "GET / HTTP/1.0" 200 1316
128.125.229.195 - - [23/Feb/1999:10:32:09 -0800] "GET / HTTP/1.1" 200 1316
```

 * (yXX) Error Log: All excetions are stored here with what and reason

```
[Tue Feb  6 13:45:02 1999] httpd: access to /home/
scf-13/csci665/www/cocomo/member.html failed for sunset.usc.edu, reason: No file matching URL: /cocomo/member.html from http://nunki.usc.edu:8080/cocomo/
```

## Application Programmer’s Interface 
 * API will be deployed as a form of Web services