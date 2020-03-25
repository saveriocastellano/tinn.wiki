TINN Web is a super simple web framework for TINN which provides the following functionalities:
* simple functions to ease the processing of HTTP requests
* customizable error handler to generate valid HTTP responses even when things go wrong
* generation of HTTP response
* support for dynamic webpages through `<?js ?>` tag (same as `<?php ?>` tag)
* include functions for dynamic pages equivalent to `require`, `require_once`, `include`, `include_once` of `php`
* web controller to map URLs to pages or request handlers

# Install
Install through the `tinn` `install` command as a local package:
```sh
tinn install tinn_web 
```
Or as a local package by adding the `-g` flag:
```sh
tinn install tinn_web -g
```

# Pages and request handlers
Requests are processed by `pages` and `request handlers`. When a request comes, the controller first checks whether one of the register request handlers can handle that request, if not then it checks whether the request maps to one of the existing `pages`. Pages are dynamic html files that can embed javascript code by using the `<?js ?>` tag. 
