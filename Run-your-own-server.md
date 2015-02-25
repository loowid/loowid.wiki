# Run on own server

[LooWID stack](http://stackshare.io/loowid/loowid) is based in the following technologies:

Development frameworks:
* NodeJS
* Express
* MongoDB
* AngularJS
* WebRTC
* LESS

We also use some technologies to simplipfy all the development process:
* Grunt
* npm
* JSHint
* git

  
## How to Install

The first you need to do is install nodeJS, git and mongodb. Take a look to these tutorials to know how to do it in your SO:
* [http://git-scm.com/book/en/v2/Getting-Started-Installing-Git](Install git client)
* [Install MongoDB](http://docs.mongodb.org/manual/installation/)
* [http://nodejs.org/](Install nodeJS)

Now download LooWID source code with git client from a system console

      `git clone https://github.com/loowid/loowid /install/dir`


Once you've got the code, we recommend to install a cert. If you want it for a valid domain you can get one from ``` http://www.cert-depot.com/``` , but you can also run it with self-signed one. Save them as private.pem and public.pem in the root app directory.

If there isn't certificate available loowid startup in http port.   When https port is running, http port is used only to redirect to https port. 

Now, you can install all the stuff necessary to run the LooWID, just execute the following commands:
      
  * `npm install --production`
  * `npm start`

Ready to run:

  Connect to https://localhost/ or https://your-domain/ and enjoy!

**Note**: If you want to work with the **latest stable release** then you must clone  https://github.com/loowid/loowid/tree/1.1.0

## Docker

  If you feel that there are to many steps to install loowid you can run our [https://www.docker.com/whatisdocker/](Docker)image. You can find it at
  
  https://github.com/loowid/loowid-docker

or in the docker's public repository

  https://registry.hub.docker.com/u/loowid/loowid/

Previously you'll need to install Docker in your server: [https://docs.docker.com/installation/#installation](How to install docker). 
  
## Run it for development 

The steps are the same that in production but you have to remove `--production` in the `npm install --production` step and start LooWID with the command `grunt` 

You have several options to use with `grunt`:
  
`grunt` (Default development server)
  
	 * `grunt cluster`	: Run cluster server with 2 nodes (--nodes=N change default value)
	 * `grunt prod`		: Run production environment do not watch for code changes
	 * `grunt test`		: Run unit tests

	 ```
	 Use --port=80 --sport=443 --bport=8000 to change default port values.
	 And --mongodb=off to don't startup mongodb and provide it independently
	 ```
	 ```
	 grunt cluster --sport=9090 --port=8080 --bport=7000 --nodes=3 
	 listen in ports 8080, 7001, 7002, 7003 (http) and 9090 (https).
	 ```
	 ```
	 grunt --port=8080 
	 will listen in ports 443 (https) and 8080 (http).
	 ```
	 ```
	 grunt --mongodb=off 
	 won't startup mongodb
	 ```
   
**Note:** If you get some npm packages errors try `npm update` (We had that errors on Windows 7 64bits)
  
## Configuration

  There are some environment variables you may set to configure your loowid deployment. 
  Check your hosting provider documentation in order to know how to set this values, for example, with openshift you can type:
  ```
  	rhc env set VARIABLE=VALUE -a app
  ```
if you run in linux you can set them using: 

```
 export VARIABLE=VALUE
```



  1. Credentials to access to some admin resources (debug level and stats). By default admin/admin.

  ```
  ADMIN_USERNAME=<your-admin-username>
  ADMIN_PASSWORD=<your-admin-password>
  ```
  2. Chrome plugin extension id. Set the id of your own plugin extension for screen sharing. A generic domain plugin will be used by default.
  
  ```
  CEXTID=<generic-domain-plugin-id>
  ```
  3. Enable [STUN/TURN service](https://github.com/loowid/loowid/wiki/LooWID's-communication-stack) on [XirSys](https://xirsys.com/).
  
  ```
  XIRSYS_DOMAIN=<xyrsis domain>
  XIRSYS_USER=<xyrsys usename>
  XIRSYS_SECRET=<xyrsys password>
  ```
  4. Room timeout. The number of days that a room can be active on the server before expires (15 days by default).

  ```
  ROOM_TIMEOUT=15
  ```
  5. Path to certificate files. By default `public.pem` and `private.pem` in the same folder, you could set the full path to your own certificate files.

  ```
  PUBLIC_KEY=<path-to-your-cert-public.pem>
  PRIVATE_KEY=<path-to-your-privatekey.pem>
  ```

  6. LTI Producer Configuration. The consumer connects with multiple LooWID rooms depends on LTI context, the first user with OWNER_ROLE will be the room owner. 
  The loowid producer entrypoint is configured with LTI_PATH (/lti). Set LTI_DOMAIN if your host is behind a proxy with other domain than req.headers.host. [See more about LTI](https://github.com/loowid/loowid/wiki/Setting-up-IMS-LTI-connection)

  ```
  LTI_KEY=<lti-key>
  LTI_SECRET=<lti-secret>
  LTI_PATH=<lti-url>
  LTI_DOMAIN=<lti-host>
  LTI_OWNER_ROLES=<lti-owner-role1>,<lti-owner-role2>,...
  ```

  7. Control host and port for websocket connection. 

  ```
  WS_HOST=<websocket-host-server>
  WS_PORT=<websocket-port-server>
  ```

  8. MongoDB URL. By Default loowid uses localhost to connect with mongodb, set one of this variables to connect to another URL. 

  ```
  MONGOLAB_URI=<MongoDB URI>
  MONGOHQ_URL=<MongoDB URL>
  ```