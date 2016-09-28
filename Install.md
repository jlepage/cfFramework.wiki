
How to install... 

### First, download the sources

Go to the github repository and download the [master branch](https://github.com/jlepage/cfFramework/tree/master).

### Unzip the sources on your webapp context

Unzip the sources of the master branch on your webapp context.
All files should be on base of your website.

### Default tree folders

    /base
        ... cfFrameworks files
    /controllers
    /helpers (optionnal)
    /model (very subjective, your objects model)
    /services
    /viewing
         /layouts
         /views
         /widgets
     /Application.cfc
     /index.cfm

### Configure and start your webservices

That part depends on your hosting environnement, please refere to your cfml engine (Lucee, Railo or Coldfusion)

### Test your installation

You should see a cfFramework welcome page ;) 

###  Edit Application.cfc 

Edit your configuration for your application.
See [Configuration section](Configuration) for more information.
