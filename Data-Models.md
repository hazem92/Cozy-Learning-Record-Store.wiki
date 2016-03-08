The Data Models for the Couch DB was created with respect to the Spec of The Tin Can standard: 
https://github.com/adlnet/xAPI-Spec/blob/1.0.3/xAPI.md. The implementation of the below described Data Models can be found in /server/models, where we had also commented some features not yet implemented or not used in this stage of our project. Our principil mission is to show the compatibility between LRS spec and Cozy cloud.   

### Data Model for Verbs    
Each verb is characterized by its **display** attribute for human readable representation of the Verb in one or more languages, and its **id** attribute that references to the list of verbs used by Tin Can Standard, found here : http://xapi.vocab.pub/datasets/adl/ . 
### Data Model for Actors     
In Tin can specification, Actor can be simply one Agent or a group of agents which can be determined with the **ObjectType** attribute. In the second case, the **member** attribute is used to describe the list of agents. Evry actor has a **name** attribute and a **mbox** attribute (mail box) used to identify the actor.  
### Data Model for Activities      
Each activity is composed by a **name**,type,**moreInfo** and **description** attributes. The last two attributes are used to add more description to the activity stored.   
### Data Model for Statements      
May be this is the most important Data Model in Tin can Standard. It is used to store statment send by LMSs to the Cozy cloud, precisly Couch DB. What we currently implement is **actor**,**verb**,**object** and **timestamp** attributes. We commented not used attributes since we are trying a basic use of the LRS and showing its compatibility with the cozy cloud. We reduced the **object** attribute to Activity or Actor definitions since its definition in the spec is a bit ambiguous. 