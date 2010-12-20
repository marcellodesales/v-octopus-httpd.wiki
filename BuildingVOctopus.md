
# Introduction 

I'm assuming you have basic knowledge of Apache ANT and its build.xml file structure, as well as of JAVA :) (of course!) The only thing you need to do is to run:

'ant package' so you will generate:
 * An exec directory containing the distributed v-octopus web server;
 * A zip file from v-octopus web server.

# Details 

Using Eclipse IDE, ran the server-side build and the output was as follows:


Here is the output of my first package that was uploaded into Google Code Downloads section:

```
Buildfile: /home/marcello/development/workspace-sfsu/voctopusHttpd/build.xml
init:
del:
compile:
    [javac] Compiling 53 source files to /home/marcello/development/workspace-sfsu/voctopusHttpd/tmp/classes
dist:
   [delete] Deleting: /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/MANIFEST.MF
      [jar] Building jar: /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/02-27/v-octopus-webserver-200802272257-0.2.2.1-b50.jar
     [copy] Copying 1 file to /home/marcello/development/workspace-sfsu/voctopusHttpd/dist
package:
   [delete] Deleting directory /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/exec
    [mkdir] Created dir: /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/exec
    [mkdir] Created dir: /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/exec/bin
    [mkdir] Created dir: /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/exec/conf
    [mkdir] Created dir: /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/exec/logs
    [mkdir] Created dir: /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/exec/scripts
    [mkdir] Created dir: /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/exec/webocean
    [mkdir] Created dir: /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/exec/src
     [copy] Copying 35 files to /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/exec/src
     [copy] Copying 1 file to /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/exec/webocean
     [copy] Copying 1 file to /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/exec/webocean
     [copy] Copying 1 file to /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/exec/bin
   [delete] Deleting: /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/v-octopus-webserver-0.2.2.1.jar
     [copy] Copying 1 file to /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/exec/conf
     [copy] Copying 1 file to /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/exec/conf
      [zip] Building zip: /home/marcello/development/workspace-sfsu/voctopusHttpd/dist/v-octopus-webserver-0.2.2.1.zip
release:
 [gcupload] The upload URL is https://v-octopus.googlecode.com/files
 [gcupload] Attempting to connect (username is marcello.sales)...
 [gcupload] Sending request parameters...
 [gcupload] Sending file...
 [gcupload] Upload finished. Reading response.
 [gcupload] HTTP Response Headers: {null=[HTTP/1.1 201 Created], Set-Cookie=[PREF=ID=c211218b2d39127a:TM=1204181838:LM=1204181838:S=kNVCh9945beVGtpm;
expires=Sat, 27-Feb-2010 06:57:18 GMT; path=/; domain=.google.com], 
Date=[Thu, 28 Feb 2008 06:57:18 GMT], Content-Type=[text/html; charset=ISO-8859-1], 
Server=[codesite_downloads], Transfer-Encoding=[chunked], Cache-Control=[private, x-gzip-ok=""], 
Location=[http://v-octopus.googlecode.com/files/v-octopus-webserver-0.2.2.1.zip]}
 [gcupload] File uploaded successfully.
BUILD SUCCESSFUL
Total time: 4 seconds

```