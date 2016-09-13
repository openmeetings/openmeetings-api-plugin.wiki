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