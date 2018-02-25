### Overview
This project is an attempt towards building a system that helps users learn, discover and review places they have been to or planning to go. A plethora of information can be found on various websites, our system aims to give users the ability to save their trips plan on deciding holiday destinations recommendations by verified reviewers.

### Domain Objects  
  * City
  * Country
  * Destinations
  * State
  * Trips
  * Reviews
  * Likes
 
There are three types of users of the system. Some of the ways they interact with the system are listed below:
* **_System administrator_**: Maintains control and has all rights to add, modify and/or remove the records. 
* **_Users(Registered and unregistered)_**: Can include public figures who will have a verified account type. These users can browse, create custom trips, compare destinations they are interested in, follow other users. Registered users can also provide their own reviews. 
* **_Owners_**: They are owners who can list their properties to the existing database. They can also browse through a custom dashboard to view the ratings and comments. They can also reply to comments on their properties.

### Relationships between users:
* **_System Administrator_**: 
  * Admin can revoke a user’s account rights 
  * Admin can remove a user’s review comment
* **_User_**: 
  * User can like another user’s review comment
  * User can follow another user
* **_Owner_**:
  * Can comment on another user’s comment about his property
  * Can like another user’s review comment

### Relationships between users and domain objects:
* **_City_**:
  * View city
  * Users can compare cities
  * Users can add cities to trip (registered users only)
* **_Country_**:
  * View country
  * Users can add country to trip (registered user)
* **_State_**:
  * View state
  * Users can add state to trip (registered user)
* **_Destination_**:
  * View destination
  * Review destinations (registered user)
  * Add destination to trip (registered user)
* **_Trip_**:
  * Create trip (registered user)
  * Modify trip (registered user)
  * View trips (registered user)
* **_Review_**:
  * Like reviews (registered user)
  * Write reviews (registered user)
* **_Person_**:
  * Follow person (registered user)

### Relationships between domain objects with other domain objects:
* **_City_**:
  * Self-compare cities
  * Can be added to trips
* **_Country_**:
  * Can be added to trips
  * Can be viewed by user
* **_Destination_**:
  * Viewed by user
  * Destinations can be reviewed
  * Destinations can be added to trips
* **_State_**:
  * Can be added to trips
  * Can be viewed by user
* **_Trip_**:
  * Can contain restaurants
  * Can contain hotels
  * Can contain tourist attractions
* **_Review_**:
  * Can be liked
  * Can contain restaurant reviews
  * Can contain hotel reviews
  * Can contain tourist attraction reviews
* **_Person_**:
  * Can follow another user
  * Can write reviews
  * Can like reviews
  * Can create trips



### API Role in the project:

The API’s used by the system is Google places API. All responses will be processed using the JSON format. The system will primarily interact with 3 API in this category:
* **_Place search API_**: Will enable searching places which represent the domain objects like Top spots in countries Countries and Cities or restaurants and hotels. Sample queries include “Restaurants in Munich”, “Tourist spots in Mumbai”. The required parameters include the query string provided by the user and the token.
* **_Place Detail API_**: Gives detailed information about a particular place like ratings, comments, price range, address etc..The required parameters include the placeid and the token.
* **_Place Photos API_**: Gives the URLs of images of a particular place. The required parameters are key, photo reference and the max width and height.
