##Where is 'npm install' installing to?
* with '-g' option specified, npm will install lib modules to  [C:\Users\$username\AppData\Roaming\npm\node_moduels\].
* without '-g' option specified, npm will install lib modules to project local directory [.\node_modules].

##Installing native js module
There are times when some js modules are released with certain part in source form, and you need to rebuilt them to binaries on win32.
To do this, you most likely need 2 things: visual studio and win SDK.
For Visual Studio, you can opt for vs2010 express (free) if you don't already have one.
For SDK, on win 7, you can download windows SDK 7.1 from MSDN.
After this, you can launch your command prompt from SDK instead of normal (cmd.exe).  
![SDK](https://github.com/whoissqr/NODE/blob/master/pic/sdk.jpg)
In this way, all the MSBuild environment will be properly setup to be ready to compile the MS projects.
![SDK cmd](https://github.com/whoissqr/NODE/blob/master/pic/sdk_cmd.jpg)

![SDK build](https://github.com/whoissqr/NODE/blob/master/pic/sdk_bld.jpg)

##Common practice to manage server side js module
We can define the list of required js modules and their versions in package.json.
Then use 'npm install' to install them locally.

##Common practice to manage client (browser) side js module
You can link your client side js modules to CDN locations ~~instead of keeping them locally~~.

##What if we want to install certain modules globally
The following package.json will install <b>nodemon</b> globally and all other libs locally.
```JSON5
{
	"name": "tut1",
	"version": "0.0.1",
	"private": true,
	"scripts": {
		"start": "node ./bin/www",
		"preinstall": "npm i -g nodemon"
	},
	"dependencies": {
		"express": "~4.2.0",
		"static-favicon": "~1.0.0",
		"morgan": "~1.0.0",
		"cookie-parser": "~1.0.1",
		"body-parser": "~1.0.0",
		"debug": "~0.7.4",
		"jade": "~1.3.0",
		"pg":"4.1.1",
		"jquery":"1.8.3",
		"pg-query":"0.10.1",
		"assert":"1.1.2",
		"async":"0.9.0",
		"lodash":"2.4.1",
		"node-windows":"0.1.5",
		"osenv":"0.1.0"
	}
}
```
##How to deploy my app.js to actual operating environment,
In win32 environment, I am using [node-windows](https://github.com/coreybutler/node-windows) to run the nodeJS server as a windows service.
You can install/uninstall the http server just like normal windows service and you can also log down warning/error messages just like what you normally do for windows service.

##How to automate the http server restart during development?
During development phase, we might touch the js source code very frequently, and as a good programming practice, we may want to validate those small changes every single step. Of course, it is a pain to ctrl-c, and then 'npm start' again to restart the server every 5 minutes.
To automate this, we can use a nice tool called 'nodemon'.
Note: you shall install nodemon globally as it will be add to command line as a utility. It doesn't require any code changes to your code. 
Instead of typing 'npm start', you can now just type 'nodemon' once and leave it there. Whenever there is a code change, it will automatically take effect.