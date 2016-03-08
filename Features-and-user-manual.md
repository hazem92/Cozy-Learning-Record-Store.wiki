## This application accomplishes three main tasks :

	* The first and most important is its role as learning store record for applications 
	   using the standard Tin can (xAPI).
	   The Learning Record store uses Cozy cloud for the storage of Data (Statements,..).
 	   Applications implementing Tin can and willing to use this cozy app as an LRS can be
 	   "First-party client" or "Third-party client" towards Cozy cloud. In the second case 
 	   our cozy application will handle authentication and authorization processes (oauth2).

	* Our application gives the opportunity to the owner of Cozy cloud to get a review on 
	   the Data stored in the cloud and execute some operations easily via our user interface. 
	   The range of these operations can be easily extended.

	* Since authentication and authorization for "Third-party client" is not supported on 
	   Cozy cloud, we included an authentication and authorization server to our application 
	   to allow "Third-party client" applications (towards cozy) and implementing Tin can to 
	   use our cozy application as a Learning Record Store. 


