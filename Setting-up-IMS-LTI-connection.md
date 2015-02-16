Maybe you want to use your LooWID server for education and you'd like to use it with the LMS (Learning Management System) of your institution. You are lucky because LooWID has the ability to communicate with those systems like Moodle, Sakai, Canvas, Blackboard, Drupal... using the standar IMS LTI (IMS Learning Tool Interoperability) v1.1

## What is IMS LTI?

IMS LTI is an standard that allows to integrate remote learning applications with LMS, portals or educational environments. Those applications are called LTI producers. Systems that uses that applications are called LTI consumers.

If you want to go deeper in the standard I recommend to see this Dr.Chuck Severance's [video](https://vimeo.com/34168694) ( @csev ) explaining 

## How to enable LTI on LooWID

The consumer connects with multiple LooWID rooms depends on LTI context, the first user with OWNER_ROLE will be the room owner. The LooWID producer entrypoint is configured with LTI_PATH (/lti). Set LTI_DOMAIN if your host is behind a proxy with other domain than req.headers.host.

You must set the value of the environment variables.

```
LTI_KEY=<lti-key>
LTI_SECRET=<lti-secret>

LTI_PATH=<lti-url>
LTI_DOMAIN=<lti-host>
LTI_OWNER_ROLES=<lti-owner-role1>,<lti-owner-role2>,...  
```
* **LTI_KEY**: A key for your service
* **LTI_SECRET**: A password to authenticate the service connection

* **LTI_PATH** (optional): Relative endpoint path where the lti service is listening.
* **LTI_DOMAIN**: An alternative hostname where your service is responding. Useful if your LooWID instance is running in under special proxy configuration.
* **LTI_OWNER_ROLES**: A ',' separated list with the role names of the LMS that can be as LooWID room owner.

## How do I configure my LMS.
Depending on the LMS you want to add LTI connection you will have follow different steps in order to fill lti key, lti secret and launch url.

The first two parameters  are the ones you configured in the previous step. The launch url will be `https://<your-loowid-intance-domain>/lti``` . Take care if you changed the parameter LTI_PATH it should be the path of the launch url. 






