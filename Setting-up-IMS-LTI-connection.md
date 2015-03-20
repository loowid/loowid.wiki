# Setting up IMS LTI connection

Maybe you want to use your LooWID server for education and you'd like to use it with the LMS (Learning Management System) of your institution. You are lucky because LooWID has the ability to communicate with those systems like Moodle, Sakai, Canvas, Blackboard, Drupal... using the standard **IMS LTI (IMS Learning Tool Interoperability) v1.1**

## What is IMS LTI?

IMS LTI is an standard that allows to integrate remote learning applications with LMS, portals or educational environments. Those applications are called LTI producers. Systems that uses that applications are called LTI consumers.

If you want to go deeper in the standard I recommend to see this Dr.Chuck Severance's [video](https://vimeo.com/34168694) explaining 

## How to enable LTI on LooWID

The consumer connects with multiple LooWID rooms depending on LTI context, the first user with OWNER_ROLE will be the room owner. You must set the value of the environment variables.

```
LTI_KEY=<lti-key>
LTI_SECRET=<lti-secret>
LTI_PATH=<lti-url>
LTI_DOMAIN=<lti-host>
LTI_OWNER_ROLES=<lti-owner-role1>,<lti-owner-role2>,...  
```

* **LTI_KEY**: A key for identify your service
* **LTI_SECRET**: The secret to authenticate the service connection
* **LTI_PATH** (optional): Relative endpoint path where the LTI service is listening.
* **LTI_DOMAIN**: An alternative host name where your service is responding. Useful if your LooWID instance is running in under special proxy configuration. 
* **LTI_OWNER_ROLES**: A ',' separated list with the role names of the LMS that can be as LooWID room owner. From version 1.3.0 and above you are able to set this parameter also in your LTI connection as a custom parameter.

## How do I configure my LMS.
Depending on the LMS  where you want to add LTI connection you will have follow different steps in order to fill **LTI key**, **LTI secret** and the **launch URL**.

The first two parameters respond to the ones you configured in the previous step. The launch URL will be `https://<your-loowid-intance-domain>/lti` . Take care if you changed the parameter LTI_PATH it should be the path of the launch url. You should check the option that allows sending names and emails to the tool. It's necessary to get real names and avatars.

You can see more detailed information on:

* [How to configure an external tool in Sakai](https://trunk-oracle.nightly.sakaiproject.org/portal/help/TOCDisplay/content.hlp?docId=howdoiconfiguretheexternaltoolltisettings)
* [How to configure an external tool on Moodle](https://docs.moodle.org/22/en/External_tool_settings)
* [How to configure an external tool on Canvas](http://www.edu-apps.org/tutorials.html#canvas)






