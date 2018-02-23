This project is an attempt towards building a system that helps users learn, discover and review places they have been to or planning to go. A plethora of information can be found on various websites, our system aims to give users the ability to save their trips plan on deciding holiday destinations recommendations by verified reviewers.

* Domain Objects include: 
  * City: 
  * Country:
  * Restaurants:
  * Hotels:
  * Person:
  * Trips:
  * Reviews: 
  * Likes:
  * Tourist Spots:
 
There are three types of users of the system. Some of the ways they interact with the system is listed below:
* **_System administrator_**: Maintains control and has all rights to add, modify and/or remove the records. 
* **_Users(Registered and unregistered)_**: Can include public figures who will have a verified account type. These users can browse, create custom trips, compare destinations they are interested in, follow other users. Registered users can also provide their own reviews. 
* **_Owners_**: They are owners who can list their properties to the existing database. They can also browse through a custom dashboard to view the ratings and comments. They can also reply to comments on their properties.

### API Role in the project:

The API’s used by the system is Google places API. All responses will be processed using the JSON format. The system will primarily interact with 3 API in this category:
* **_Place search API_**: Will enable searching places which represent the domain objects like Top spots in countries Countries and Cities or restaurants and hotels. Sample queries include “Restaurants in Munich”, “Tourist spots in Mumbai”. The required parameters include the query string provided by the user and the token.
* **_Place Detail API_**: Gives detailed information about a particular place like ratings, comments, price range, address etc..The required parameters include the placeid and the token.
* **_Place Photos API_**: Gives the urls of images of a particular place. The required parameters are key, photo reference and the max width and height.
