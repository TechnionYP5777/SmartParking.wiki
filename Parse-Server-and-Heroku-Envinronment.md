# Parse Server and Heroku environment
as described in intro page , we've decided to use Parse server and Heroku environment.

* the MongoDB also included in Heroku environment 

**5.1 what is parse?**

Parse is a Backend as a service .
In other words, Pares provide you with a application development platform in the cloud. BaaS lets you focus more on the frontend and enhance user experience as the backend is being taken care of by the BaaS provider.

Parse offer a backend to store data, push notifications, social media integration for your app etc. The features provided tend to be helpful in prototyping quickly.

**5.2 why Parse and not other BaaS?**

We've consulted with people worked with Parse and other BaaS, and they all recommended on Parse as the best option.  

**5.3 add heroku to commend line**

If you want to work with Heroku environment you'll need to download the cli tool from that link:

https://devcenter.heroku.com/articles/heroku-cli

**5.4 link for Server Dashboard**

![](https://s27.postimg.org/lgv6e45qr/dashboard.png)

![](https://s23.postimg.org/ep2odpmhn/dashboard.png)

https://pm-parse-dashboard.herokuapp.com/

**5.5 API using the server**

we using parse4j library communicate with the server in our java app (also add dependency on maven)

link to parse4j github : https://github.com/thiagolocatelli/parse4j

the communication is done through 2 keys :
* appId
* restKey

