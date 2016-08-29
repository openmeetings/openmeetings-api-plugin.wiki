# Benefits of this plugin
1.  Rooms can be displayed inside a frame in a product portal, new tab, or new window.
2.  The "SOAP-user” can only login into the room for collaboration.  It will not have the access rights of OpenMeetings Admin-User, thereby securing OpenMeetings server from non-authorized access via the SOAP Gateway.  Further, "SOAP-users” cannot login to OpenMeetings administration or change user accounts via SOAP, thereby securing confidential account data.
3.  Different room types can be created.
4.  Varying levels of moderation rights can be provided to users.

# How to Create this Plugin
## Logical steps
### Create a Login page
•	Create a configuration file/page 
add OM URL
add user credentials of user with soap privileges:  There is only one OM-SOAP user in the OpenMeetings product.  Register a user in OpenMeetings with the credentials you already have (preferably with the PHP API).  Store OpenMeetings-SOAP user credentials somewhere.  
### Get Session ID
* Every user of the product portal logs in to OM using that single OpenMeetings-SOAP user.  Get the SessionID with the PHP API.  Every user saves this authenticated sid.
* Generate a hash for the currently logged in user. (you only need some unique id for that).  
call the following
http://openmeetings.apache.org/openmeetings-webservice/apidocs/org/apache/openmeetings/webservice/UserWebService.html#getRoomHash(java.lang.String,%20org.apache.openmeetings.db.dto.user.ExternalUserDTO,%20org.apache.openmeetings.db.dto.room.RoomOptionsDTO)

### Create an OpenMeetings virtual conference room
* With that sid, create a room or use public room.  Join the room with the PHP API.
Create page/function you are going to call to enter OpenMeetings virtual conference room.  In this function
   a) call /user/login (providing SOAP user credentials)
   b) call /user/hash (providing current user details inside "ExternalUserDTO user" parameter
* Then open or enter the OM room or watch recording by using the generated hash.  

## Detailed Steps
### Append the API files to the root directory of your product portal
* OmGateway.php	Api is updated to work better with all versions of PHP	
* OmRestService.php:  Api is updated to work better with all versions of PHP	
* OmRoomManager.php:  PHP API is updated to work with OM 3.1

### Create config array
* You need to create config file with these parameters (or store it in the DB) 
* "User" and "Pass" is the global Openmeetings Soap User
```PHP
	function getOmConfig() {
		return array(
			"protocol" => "http",
			"host" => "localhost",
			"port" => "5080",
			"context" => "openmeetings",
			"user" => "soapuser",
			"pass" => "12345",
			"module" => "MyCms" 
		);
	}
```
### Get Room Hash for the User to enter
use the OmGateway with the config, to get authorized SID for the user with Soap access.
call `OmGateway::login` method
```PHP
	$gateway = new OmGateway(getOmConfig());
	if ($gateway->login()) {
		// do some logic gere
	} else {
		// notify user on bad config
	}
```
### Create a room to enter
* Create a room array (`externalId` is required parameter, `externalType` will be set to `module` from config)
```PHP
	function getRoom() {
		return array(
			'id' => null // stored room_id can be used here
			, 'name' => 'My CMS room'
			, 'comment' => 'Created by SOAP-Gateway'
			, 'type' => 'restricted' // interview/conference
			, 'numberOfPartizipants' => 16
			, 'isPublic' => false
			, 'appointment' => false
			, 'moderated' => true
			, 'audioOnly' => false
			, 'allowUserQuestions' => true
			, 'allowRecording' => true
			, 'chatHidden' => true
			, 'externalId' => 'room_id_in_my_cms'
		);
	}
```
* call `OmGateway::updateRoom` method
```PHP
	global $gateway;
	$room_id = $gateway->updateRoom(getRoom()); //store it somewhere to reuse
```
* create user array by calling `OmGateway::getUser($login, $firstname, $lastname, $profilePictureUrl, $email, $userId)`

* create options array:
```PHP
	array("roomId" => $room_id, "moderator" => true, "allowRecording" => true)
```
* Call `OmGateway::getSecureHash($user, $options)`
+ Check result
in case http://openmeetings.apache.org/openmeetings-db/apidocs/org/apache/openmeetings/db/dto/basic/ServiceResult.html#getType() == SUCCESS

* Open or enter OM room
```PHP
	$gateway.getUrl() ."/hash?&secureHash=" . $hash . "&scopeRoomId=" . $room_id . "&language=" . $language;
```
