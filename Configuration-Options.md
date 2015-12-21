## Configuration Options

***

The Watchtower config file (webroot\app\config\watchtower.php) is meant to give you control over which views to load and provide access to the varying parts of the package. The file itself contains some other miscellaneous options as well.

* [Access Control](#access-control)
* [Views](#views)
* [Dashboard Links](#dashboard-links)
* [Miscellaneous](#miscellaneous)

***

### Dashboard Links
By editing the dashboard section of the config file you can change what links are presented to your admins. You can add more, change the order, colour and icons, or even remove them altogether. For more customization of the layout, you can also edit the view used for the dashboard. *(:scroll: config option : watchtower.views.layout.adminlinks)*
######Default Appearance
![Default Appearance](http://i.imgur.com/zYBjWsF.png)
###### Custom Arrangement
![Default Appearance](http://i.imgur.com/6tTNfX8.png)

***

### Miscellaneous
While most of these options are pretty self explanatory, here is a bit of info on them.

**Site Title**
If you don't like "Watchtower", you can rename it to whatever you like.

**Default Theme** : 
Watchtower loads the css for whatever named bootstrap theme from https://www.bootstrapcdn.com/bootswatch/ so you can pick any of the many choices there. Or you can alter the master.layout and load them locally or not at all. Default is for **spacelab**. *(Flatly is also pretty cool for a material look.)*

***

### Access Control

***

### Views