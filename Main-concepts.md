
### App (application)

That's the main object, the container of your application.
Your Application.cfc will (or should) extend it.


### Config
Config object contain :   
* your parameters for your application.   
* Your environnements rules and parameters
* Your contexts rules
* your routes


### Env (environment)

A environment is a one or group of software environment with same configuration.    
By example, you development configuration can be set as "debug environment" (in opposition of production).

Environment is detected on application startup process, so it's a almost a constant.


### Context

A context is a pure self-determined name by some (http) resquest rules.    
So it will be redetected on every requests.   
By example, we can decide to have different contexts based on domain names.    


### Route

### Controllers

### Views

### Services

