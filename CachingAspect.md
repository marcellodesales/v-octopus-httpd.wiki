
# Introduction 

Caching is an important cross-cut concern to be implemented in the server. Although we will be implementing the default Http/1.1 protocol mechanism, vOctopus will also add this feature internally by the implementation of retention mechanisms. Preliminary tests have shown that performance can be improved by more than 50% in speed just by avoiding I/O operations for large files. However, retention time for these files require further investigation and decide which types should be cached in-memory, etc. 

As we need to evaluate retention policy, we will primarily be using MD5 computation as the key to the files. Investigation on the best approach must be considered. 

 * http://en.wikipedia.org/wiki/Md5
 * http://ostermiller.org/utils/MD5.html
 * http://www.twmacinta.com/myjava/fast_md5.php

# Details 

The first tests for caching was done with a basic Aspect that advices on the method that loads the ascii files' lines into memory. By using the "around" advice, the execution of the method String[] getResourceLines() is intercepted and the result of the execution of that method first is evaluated to then be cached. In this way, next method calls would return the values in the cache. 

## Caching Ascii files 

All ascii based files, text files, are cached on the same mapping.

### Experiments Results 

Our first evaluation demonstrates an improved performance in about 52.48% for the first following requests of a text-based file of 413Kb, followed by performance improvements of about 79.43% in the fastest call. This is an obvious result since the I/O operation to load the file into memory isn't necessary anymore. On the other hand, by holding arrays of lines in-memory might be considered a long-term problem. As a consequence, further investigation on contention policies must be done in order to avoid such memory usage. For example, if the requests are coming from the same client, and considering the time frame for those requests be shorter than a defined period of time, than we should consider a "client-time" contention policy.

Next, the log of the tracer Aspect demonstrates the 2 successfully requests to that file. The requests following _Request #1_ demonstrates 2 different aspects: fast performance, faster performance. In order to understand the following behavior, a brief review of the   Java Memory Model, suggested by Brian Brian Goetz at [http://www.ibm.com/developerworks/java/library/j-jtp02244.html Java theory and practice: Fixing the Java Memory Model, Part 1] should be considered to analyze how the Garbage Collector acts on such collections.

The following file of 413Kb was read by the webserver for the experiments.

```
-rw-r--r--  1 marcello marcello 413K 2008-02-29 10:27 rfc2616.txt
```

Request #1
```
No Cache available
serving the file /home/marcello/development/workspace-sfsu/voctopusHttpd/webocean/rfc2616.txt
Now Cached
Served 127.0.0.1 in 423ms
```

Request #2
```
serving the file /home/marcello/development/workspace-sfsu/voctopusHttpd/webocean/rfc2616.txt
Now Cached
Served 127.0.0.1 in 201ms
```

Request #3
```
serving the file /home/marcello/development/workspace-sfsu/voctopusHttpd/webocean/rfc2616.txt
Now Cached
Served 127.0.0.1 in 207ms
```

Request #4
```
serving the file /home/marcello/development/workspace-sfsu/voctopusHttpd/webocean/rfc2616.txt
Now Cached
Served 127.0.0.1 in 215ms
```

Request #5
```
serving the file /home/marcello/development/workspace-sfsu/voctopusHttpd/webocean/rfc2616.txt
Now Cached
Served 127.0.0.1 in 226ms
```

Request #6
```
serving the file /home/marcello/development/workspace-sfsu/voctopusHttpd/webocean/rfc2616.txt
Now Cached
Served 127.0.0.1 in 88ms
```

Request #7
```
serving the file /home/marcello/development/workspace-sfsu/voctopusHttpd/webocean/rfc2616.txt
Now Cached
Served 127.0.0.1 in 87ms
```

Request #8
```
serving the file /home/marcello/development/workspace-sfsu/voctopusHttpd/webocean/rfc2616.txt
Now Cached
Served 127.0.0.1 in 169ms
```

Request #9
```
serving the file /home/marcello/development/workspace-sfsu/voctopusHttpd/webocean/rfc2616.txt
Now Cached
Served 127.0.0.1 in 104ms
```

### CachingStaticContentAspect 

The following is the first implementation of a caching mechanism for vOctopus. This aspect code snippet must be evolved into a more organized polymorphic one as suggested by the article [http://www.aspectprogrammer.org/blogs/adrian/2004/06/implementing_ca.html Implementing caching with AspectJ - part I].

```
package edu.sfsu.cs.csc867.msales.voctopus.aspect.cache;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

import edu.sfsu.cs.csc867.msales.voctopus.request.handler.AsciiContentRequestHandlerStrategy;
import edu.sfsu.cs.csc867.msales.voctopus.request.handler.HttpRequestHandler;

/**
 * Caching mechanism for ascii files. 
 *
 * @author marcello
 * Feb 29, 2008 10:31:18 AM
 */
public aspect CachingStaticContentAspect {

    /**
     * The main cache mechanism for the ascii files. The key for the map is the complete
     * file path in the system, and the value is the list of the lines containing on that file.
     */
    private Map<String, String[]> asciiCache = new ConcurrentHashMap<String, String[]>();
    
    /**
     * This pointcut identifies the call for the getResourceLines from any request handler
     * @param handler
     */
    pointcut returningAsciiFiles(HttpRequestHandler handler) : 
            target(handler) && execution(* HttpRequestHandler.getResourceLines()); 
    
    /**
     * Advice around the pointcut "returningAsciiFiles".
     * @param handler is an instance of any handler. The idea is to have a polymorphic version
     * of this method.
     * @return the list of the lines of a given ascii files from the cache after the first
     * request to this method and a file.
     */
    String[] around (HttpRequestHandler handler) : returningAsciiFiles(handler) {
        if (handler instanceof AsciiContentRequestHandlerStrategy) {
            String key = handler.getRequestedFile().getAbsolutePath();
            String[] cachedLines = this.asciiCache.get(key);
            if (cachedLines == null) {
                System.out.println("No Cache available");
                cachedLines = proceed(handler);
                this.asciiCache.put(key, cachedLines);
            } 
            System.out.println("Now Cached");
            return cachedLines;
        } else {
            return proceed(handler);
        }
    }
}
```