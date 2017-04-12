## Pre-requirement
* Using v0.11.0
* For test purposes we are using [ft-demo-website](https://github.com/FanaticalTest/ft-demo-website)
* Docker (if you want to use it, it is optional)

## Introduction
There 3 ways of using Hoverfly:
* Using mainly for [stubb](https://github.com/FanaticalTest/ft-poc-service-virtualization/wiki#glossary) purpose, we set a json file that configure the appropriate answer we want. Mainly there are static answers. You can see the [demo](https://github.com/FanaticalTest/ft-poc-service-virtualization/tree/master/hoverfly).
* Using as simple mock with [middleware](http://docs.hoverfly.io/en/latest/pages/keyconcepts/middleware.html) in python.
* Have a more complexe mock for complex workflows using Hoverfly Java.

## Demo
For the demo we took the first way of doing, just stubbing. You can see the [demo](https://github.com/FanaticalTest/ft-poc-service-virtualization/tree/master/hoverfly). We are mainly 2 simples configurations:
1. We record a api call. We have created a bash script that generate the json file you will need to reuse for replay purpose.
2. We replay the api call. We have created a seperate bash script that start locally a replay api call. It will use the json of the first step.

That's it!

## Docker
Now when you have your json for replay you can create a docker for stubbing. Just one single command line:
```docker run -d -p 8888:8888 -p 8500:8500 spectolabs/hoverfly:latest -import ${HOVERFLY_JSON_URL}```


## References
* [Hoverfly website](https://hoverfly.io/)
* [Documentation Hoverfly](https://docs.hoverfly.io/en/latest/)
* [Documentation Hoverfly Java](https://hoverfly-java.readthedocs.io/en/latest/)
* [Docker](https://hub.docker.com/r/spectolabs/hoverfly/)
 