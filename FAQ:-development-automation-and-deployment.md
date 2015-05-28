##How to deploy my app.js to actual operating environment,
In win32 environment, I am using [node-windows](https://github.com/coreybutler/node-windows) to run the nodeJS server as a windows service.
You can install/uninstall the http server just like normal windows service and you can also log down warning/error messages just like what you normally do for windows service.

##How to automate the http server restart during development?
During development phase, we might touch the js source code very frequently, and as a good programming practice, we may want to validate those small changes every single step. Of course, it is a pain to ctrl-c, and then 'npm start' again to restart the server every 5 minutes.
To automate this, we can use a nice tool called 'nodemon'.
Note: you shall install nodemon globally as it will be add to command line as a utility. It doesn't require any code changes to your code. 
Instead of typing 'npm start', you can now just type 'nodemon' once and leave it there. Whenever there is a code change, it will automatically take effect.