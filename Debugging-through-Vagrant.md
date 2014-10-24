## Overview
Every IDE will have a little bit different approach for debugging
The screenshots below are for WebStorm 8, this IDE is not required and is described here just a reference

## Port forwarding
using `Vagrantfile` to forward port does not always work, a workaround is to use ssh port forwarding
```sh
vagrant ssh -- -L 5858:127.0.0.1:5858
```
This will open an ssh console into the VM with node debug port (5858) bound to host machine, you simply run `make` to run the server now, as usual.

If you want a more automated approach you can use
```sh
vagrant ssh -c make -- -L 5858:127.0.0.1:5858
```
this will open a console and automatically run `make`

You can bind this command to a button in your IDE example

![image](https://cloud.githubusercontent.com/assets/1814900/3603365/844bcc0a-0d16-11e4-86bf-9f943589e6a3.png)
#### Note
Above Git shell was used, since windows default shell can't run `ssh`

## Debugging
To debug the server you need to forward the 5858 port (see above), and run the server, note that you need to wait for the below message before you can start debugging
```
debugger listening on port 5858
``` 

Any tool that debug Node.js in host machine is now capable of debugging the Node.js process in vagrant machine
we will (again) take the example of WebStorm
In Run/Debug configuration we add `Node.js Remote Debug` and make it listen to port `5858`

![image](https://cloud.githubusercontent.com/assets/1814900/3603514/c463d016-0d17-11e4-9b07-087b639ac899.png)

## Make Node.js wait for you to Debug
By default the website will start running and won't wait for you to debug it
so if you want to debug a script that runs at the boot of website
you open `grunt/server.js`
you find a line that looks like this
```js
    server = fork(serverPath, {
      execArgv: ['--debug'],
      stdio: ['ignore', 1, 2]
    });
```
and change it into something like this
```js
    server = fork(serverPath, {
      execArgv: ['--debug-brk'],
      stdio: ['ignore', 1, 2]
    });
```
basically you are telling Node.js not to start until you start debugging it

## Debugging the build process
the Website Boot consist of two Node.js processes not just one
1- a build process to watch files for changes and build client part
2- a server process that handle HTTP requests
by default you can only debug the one that server request
if you want to debug the build process
in Makefile find this line
```
run:
	@killall node
	@node ./bin/scripts/run.dev.sane.sh
```
and change it into something like
```
run:
	@killall node
	@node --debug ./bin/scripts/run.dev.sane.sh
```
#### Note
debug is disabled on build process to avoid port collision