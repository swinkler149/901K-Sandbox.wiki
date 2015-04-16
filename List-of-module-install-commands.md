Note: npm must be run as root (or using sudo); bower may NOT be run as root (or using sudo)

# Server setup

* npm install -g generator-angular-fullstack
* npm install -g generator-angular
* npm install -g grunt grunt-cli
* npm install jquery

* bower install esri-leaflet

* npm install (to resolve dependencies and fill node_modules)
* bower install (to resolve dependencies and fill bower_stuff)

* grunt (to perform grunt automation tasks designated in gruntfile.js)

### LiveReload
LiveReload must be installed on the server -- see installers here http://livereload.com/ 

The default port is 35729 which must be forwarded or else a long load time will be caused for external users until the connection times out.