In this page we will try to expose the architecture of our application and give some hints about its developement and deployement on a cozy instance ( either a virtual machine for developement or a real instance ). 

### Architecture        
The project is divided mainly in two parts : client side and server side. In the client side you can find css, js and html files for the user inteface implementation. this is the part responsible for displaying informations cantained in the LRS to the user. In the server side, we have implemented the LRS and the authorization and authentification servers:         
**LRS :**        
We define the models to be used by CouchDB in **/models** (like described in this wiki) and controllers in **/controllers** . We added a public controller to be used four routes to be not tratead by the cozy proxy. 
                       
**Oauth2:**         
The rest of files is dedicated to the implementation of the ouath 2 server. We use for test a dir **/db** to store user and client infos. 


### Development       
For inforamation related to cozy app process, you can find all informations in their dev guide : 
[https://dev.cozy.io](https://dev.cozy.io)