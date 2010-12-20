
# Introduction 

This document describes the basics to install the server. 

# Setup 

 # First, you need to download one of the releases deployed at the Downloads main section and unzip the package contents into a directory of your preference. 

 # Change the values of the constants at INSTALLED_DIR/conf/httpd.conf

 # Verify the value of the constant '_DocumentRoot_' and verify the files located on that. Make sure that directory contains a file that matches one of the default files described by the constant '_DirectoryIndex_': 

 # Run the script called _voctopus-start.sh_ to run the server. At this point you should see the following message: 

```
V-Octopus Web Serving running, waiting connections on port 1025
```

Where 1025 is the port chosen in your machine. You should specify the localhost as the domain. In this case, hit your preferred browser at http://localhost:1025. 