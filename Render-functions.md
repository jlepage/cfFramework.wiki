
## Main functions

### get(paramName)
get a Parameter from configuration    

### getContext()
get the current context from configuration    

### getSession()
get the current session object    

### getHttpRequest()
get the current HttpRequest object    

### getUrl(routeId, args)
get and build an URL by routeID with args parameters on URL    

.    

## Args object functions

### args.has(argumentName)
Test if "argumentName" exists on arguments passed on render function by your controller

### get(argumentName, defaultValue)
get the argument passed on render function by your controller
if not found, return defaultValue (defaultValue is an optionnal argument)

.    

## User functions

### getUser()
get Current logged user (or false)

### isLoggedIn()
test if a user is logged on framework

### isAnonymous()
test if nobody is logged

.    

## Rendering functions

### view(viewFile, args, layoutFile)
return the rendering of viewFile with args, based on layoutfile.
Args and layoutfile arguments are optionnals.

### widget(widgetFile, args)
return the rendering of a widget with args.
Args is optionnal

### render(viewFile, args, layoutFile)
Same as view function, but output is directly writed not returned by function.

.    

## Debug and others functions

### getVersion()
return the version of cfFramework

### getCopyrights()
return copyrihts of cfFramework 

### getBean(objectName)
get an object throught the IOC subsystem, should not be use on production (beurg!)

### getDebugPath()
return an array of all path tested by router
