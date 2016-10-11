Syntax :
###  parameter = defaultValue

You can override the value on your Application.cfc with

    addParam('parameter', 'value');

see [Configuration section](Configuration) for more informations.

# Defaut parameters


### skipURLIndex = false
If true, rewrite URL for skip the "index.cfm" part.

.    

## Rendering Parameters 

### viewsPath = '/viewing/views/
Path for views files

### layoutsPath = '/viewing/layouts/'
Path for layouts files

### widgetsPath = '/viewing/widgets/'
Path for widgets files

.    

## Object name parameters

### render = 'RenderBase'
Render object, cffwk.base.Render.cfc

### defaultController = 'DefaultCtrl'
Default controller called when no controller is specified on route.    
Or if no route match, defaultControllerAction function of defaultController is called.    

### defaultControllerAction = 'defaultAction'
Default action called when no action is specified on route.    
Or if no route match, defaultControllerAction function of defaultController is called.    


.    

## Authentication

### authentication = false
Enable authentication part of cfFramework

### loginURL = '/sign-in'
Humm well, the login uri I guess

### sessionUserDAO = 'UserDAO'
The User DAO Object (must implements cffwk.model.users.io.UserDAOInterface)

### sessionUserBean = 'User'
The User bean (must implements cffwk.model.users.UserInterface)

### sessionProfilBean = 'Profil'
The User Profil Bean (must implements cffwk.model.users.ProfilInterface)

.    

## IOC Parameter

### beanFactory = 'cffwk.ext.ioc'
The IOC bean ([DI/1 writed by Sean Corfield](https://github.com/framework-one/di1) at this time)

### iocPath = '/base,/controllers,/helpers,/model,/services'
The IOC search path

### iocSingletonRegex = '(Render|Router|Queue|Ctrl|Controller|DAO|Gw|Gateway|Service|Srv|Factory|Helper|Singleton)$')
The IOC Regex for determine singletons

### iocExcludeArray = ['App.cfc', 'Config.cfc', 'AbstractController.cfc', 'AbstractService.cfc']
The IOC Bean to exclude
