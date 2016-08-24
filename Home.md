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
* Find the Config files 
* "User" and "Pass" is the global Openmeetings Soap User

		function getOmConfig() {
			global $CFG;
			return array(
					"protocol" => $CFG->openmeetings_protocol,
					"host" => $CFG->openmeetings_host,
					"port" => $CFG->openmeetings_port,
					"context" => $CFG->openmeetings_context,
					"user" => $CFG->openmeetings_user,
					"pass" => $CFG->openmeetings_pass,
					"module" => $CFG->openmeetings_moduleKey 
			);
		}

### Get Room Hash for the User to login
use the OmGateway with the config, to get an ssid, from the default user (which has Login/Room/Soap access).
* getUser
call http://openmeetings.apache.org/openmeetings-webservice/apidocs/org/apache/openmeetings/webservice/UserWebService.html#login(java.lang.String,%20java.lang.String)

		function getOmUser($gateway) {
			global $USER;
			$pictureUrl = moodle_url::make_pluginfile_url(context_user::instance($USER->id)->id, 'user', 'icon', NULL, '/', 'f2')->out(false);
			return $gateway->getUser($USER->username, $USER->firstname, $USER->lastname, $pictureUrl, $USER->email, $USER->id);
		}
* getSecureHash
+ Check result
in case http://openmeetings.apache.org/openmeetings-db/apidocs/org/apache/openmeetings/db/dto/basic/ServiceResult.html#getType() == SUCCESS

+ Get SID
you will get SID 
as http://openmeetings.apache.org/openmeetings-db/apidocs/org/apache/openmeetings/db/dto/basic/ServiceResult.html#getMessage()

		function getSecureHash($user, $options) {
				$rest = new OmRestService();
				$response = $rest->call(
						$this->getRestUrl("user") . "hash"
						, RestMethod::POST
						, $this->sessionId
						, http_build_query(array("user" => json_encode($user), "options" => json_encode($options)), '', '&')
						, null
						, "serviceResult"
					);
				if ($rest->isError()) {
					echo '<h2>Fault (Service error)</h2><pre>';
					print_r($rest->getMessage());
					echo '</pre>';
				} else {
					if ($response["type"] == "SUCCESS") {
						return $response["message"];
					} else {
						echo '<h2>Error While signing into OpenMeetings, please check credentials</h2><pre>' . $response["code"] . '</pre>';
					}
				}
				return -1;
			}

### Create and display a room to enter
* Create a room
externalType/externalId are both strings and both required parameters

		function getRoom(&$openmeetings) {
			setRoomName($openmeetings);
			return array(
					'id' => $openmeetings->room_id > 0 ? $openmeetings->room_id : null
					, 'name' => $openmeetings->roomname
					, 'comment' => 'Created by SOAP-Gateway'
					, 'type' => $openmeetings->type
					, 'numberOfPartizipants' => $openmeetings->max_user
					, 'isPublic' => false
					, 'appointment' => false
					, 'moderated' => 1 == $openmeetings->is_moderated_room
					, 'audioOnly' => false
					, 'allowUserQuestions' => true
					, 'allowRecording' => 1 == $openmeetings->allow_recording
					, 'chatHidden' => 1 == $openmeetings->chat_hidden
					, 'externalId' => $openmeetings->instance
			);
		}

* How to display room:  Create instance of OmGateway:  Renderer.php 
($gateway->getSecureHash)

		$gateway = new OmGateway(getOmConfig());
		if ($gateway->login()) {
			$allowRecording = $openmeetings->om->allow_recording != 2;
			if ($openmeetings->om->is_moderated_room == 3) {
				$becomemoderator = true;
			}
			// Simulate the User automatically
			if ($openmeetings->om->type != 'recording') {
				$hash = getOmHash($gateway, array("roomId" => $openmeetings->om->room_id, "moderator" => $becomemoderator, "allowRecording" => $allowRecording));
				$url = $gateway->getUrl() . "/swf?&secureHash=" . $hash
					. "&scopeRoomId=" . $openmeetings->om->room_id
					. "&language=" . $openmeetings->om->language;
			} else {
				$hash = getOmHash($gateway, array("recordingId" => $openmeetings->om->room_recording_id));
				$url = $gateway->getUrl() . "/recording/" . $hash;
			}
			if ($hash != "") {
				$height = $openmeetings->om->whole_window > 0 ? "100%" : "640px";
				$out .= html_writer::empty_tag("iframe", array(
						"src" => $url,
						"class" => "openmeetings" . ($openmeetings->om->whole_window > 0 ? " wholeWindow" : "")
				));
			}
		} else {
			echo "Could not login User to OpenMeetings, check your OpenMeetings Module Configuration";
			exit();
		}
		$out .= $this->_footer($openmeetings);
		return $out;
	}
* Open or enter OM room

"http://localhost:5080/openmeetings/swf?&secureHash=" . $hash . "&scopeRoomId=" . $room_id . "&language=" . $language;
