
## Basic configuration
On your Application.cfc you should have a setParams() function for perfectly set your application.    
In this purpose, you can define a parameter easly just by calling this function :     

    addParam('myParameter', 'myValue');

You can also override default configuration in the same way.    
(TODO: add the list of parameters from default configuration)    


## Environnements configuration
An environnement is referering to your hosting environnements.   
You surely want to configure once at all parameters whatever they are for development, test or production.   
With cfFramework is easly to set up.   
Remember that the environnement is only setup once at startup and never change (unless you'r reloading app).   


### Define Environnements
You must define a rule (or more) for detecting your environnement (by default is "debug"). 

    addEnvRule( new base.conf.elements.SimpleEnvRule(hostname = 'localhost', name = 'debug') );
    addEnvRule( new base.conf.elements.SimpleEnvRule(ip = 'x.x.x.x', name = 'debug') );

Rules must be a implementation of "base.conf.elements.EnvRuleInterface", so you can use SimpleEnvRule of cfFramework or create your own.   
SimpleEnvRule must be initiated with a name and a hostname or an ip.


### Define Environnement Parameters
You can easly set parameters for a specific environnement like this : 

    addParamByEnv('debug', 'myParameter', 'debugValue');
    addParamByEnv('prod', 'myParameter', 'productionValue');

Is pretty easy, isn't it ?

## Contextes
A context is a name determined by some (http) resquest rules. So it will be redetected on every requests.

### Configure contexts
You can add a context just by adding a rule with the addContextRule funtion on Application.cfc.    
ContextRule must be an implementation of "base.conf.elements.ContextRuleInterface" so you can use SimpleContextRule of cfFramework or write your own rule(s).    
SimpleContextRule expect a name and a hostname or an uri to work.    

    addContextRule( new base.conf.elements.SimpleContextRule(hostname = 'cfframework.local', name = 'full') );
    addContextRule( new base.conf.elements.SimpleContextRule(hostname = 'cfw.local', name = 'short') );


