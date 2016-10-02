

## cfFramework Startup process

When cfFramework start (or is reloaded), functions are called in a specific order.
You can override this functions on your Application.cfc to configure more precisely your web app.   
This is a view of the startup process for a better understanding.   

### newConfigObject() >= v0.10
-- Optional, this function let you override Config object by your own. --    
If you choose to have your own Config object, you have to overload this function to pass your object (instance) to the Application. Your object has to be extends Config object.

### preConfigProcess() >= 0.10
-- Optional --    
This function is called BEFORE configuration process

### setParams()
-- This function has to be in your Application.cfc --    
It will let you load your personnal configuration and override the defaults parameters.   

### Config.loadParams()
-- You can NOT override this part --   
This will detect the name of the environnement, by the environnement rules you have setted previously.    
This will also set the configuration parameters setted by environnement    
(see [configuration section](Config) and [Main concepts section](Main-Concepts))    

### preIOCLoadProcess() >= 0.10
-- Optional --    
This function is called BEFORE IOC load

### _configBeanFactory()
-- You can not override this part for now --     
This will load the IOC subsystem (aka DI/1)    

### postIOCLoadProcess() >= 0.10
-- Optional --    
This function is called AFTER IOC load

### postConfigProcess()
-- Optional --    
This function is called AFTER Configuration is loaded   
By example, you can add a specific bean to your IOC. 

### setRoutes()
This function must be overrided on your Application.cfc.   
It will configure your routes (~ url) to differents controllers.   


***

### Reloading application
You can always reload your application configuration by using argument "reload=true" on your URL.    
Like : http://localhost/index.cfm?reload=true
