# Class  UserDAO

## Class Attributes

No attributes  

## Methods

### UserDAO

**Return type:** Constructor

**Arguments:** Activity currentActivity

**Description:** 

### UserDAO

**Return type:** Constructor

**Arguments:** 

**Description:** 

### save

**Return type:** String

**Arguments:** User user

**Description:** Method that executes the query to save an user in the database 

### searchUserById

**Return type:** String

**Arguments:** int idUser

**Description:** Method that searches an user in database through his id 

### delete

**Return type:** String

**Arguments:** int idUser

**Description:** Method that executes the query to delete an user in the database  

### update

**Return type:** String

**Arguments:** User user

**Description:** Method that updates the user information in the database

### disableUser

**Return type:** String

**Arguments:** int idUser

**Description:** Method that updates the user status to disabled in the database

### searchUserByUsername

**Return type:** JSONObject

**Arguments:** String username

**Description:** Method that searches an user in database through his username 

### searchUserByName

**Return type:** JSONObject

**Arguments:** String name

**Description:** Method that searches to users in database by name 