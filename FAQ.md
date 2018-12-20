# FAQ

### 1. What does "Modlishka" mean?
It's an english pronunciation of a polish word "modliszka". Which means mantis.

### 2. Some website do not work properly. What should I do?
You will have to instruct the proxy how to handle responses that contain non trivial FQDNs, obfuscated JavaScript code, dynamically added html security attributes (like "integrity").
The following parameters will be helpful to do this:

      -rules string
        	Comma separated list of 'string' patterns and their replacements. 
      -targetRes string
        	Comma separated list of target subdomains that need to pass through the proxy 

