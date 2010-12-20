
# Introduction 

You will find important details on the features of each release of vOctopus. Look at the different features and always use the newest version available in the Downloads page. Starting from version 0.2, you can take a look at the [http://code.google.com/p/v-octopus/wiki/ArchitecturalUMLDesign ArchitecturalUMLDesign]  which describes the design decisions on the server. 

vOctopus also makes usage of another programming language for Aspect-Oriented Programming (AOP) using AspectJ 5; Loggin was the Aspect implemented for the server. For more information on AOP, just take a look at which important areas are at the section [http://code.google.com/p/v-octopus/wiki/VOctopusAspects VOctopusAspects].

You can browse the complete source code of the server at the trunk of the project's SVN repository at  
http://code.google.com/p/v-octopus/source/browse

Finally, the installations instructions are located at [http://code.google.com/p/v-octopus/wiki/InstallingVOctopus InstallingVOctopus].

# Release History 

## vOctopus 0.2.2 

 * Full support to handle file not found
http://v-octopus.googlecode.com/svn-history/r42/trunk/voctopusHttpd/docs/Screenshot-404NotFoundHandled-MozillaFirefox.png

 * Full support to Directory Listing, when it doesn't contain a file registered as DirectoryIndex
http://v-octopus.googlecode.com/svn-history/r42/trunk/voctopusHttpd/docs/Screenshot-directory-without-document-index-MozillaFirefox.png

 * Full support to ASCII files
http://v-octopus.googlecode.com/svn-history/r42/trunk/voctopusHttpd/docs/Screenshot-text-file-MozillaFirefox.png

 * Full support for Unknown files
http://v-octopus.googlecode.com/svn-history/r42/trunk/voctopusHttpd/docs/Screenshot-UnknownFileHandled-MozillaFirefox.png

 * Support to the following Apache configuration variables:
```
   http://code.google.com/p/v-octopus/source/browse/trunk/voctopusHttpd/conf/httpd.conf
```

## vOctopus 0.2 

 * First version with the updated architectural changes;

## vOctopus 0.1 

 * First draft of the server, running with the skeleton provided;