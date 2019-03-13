Input	Method or Line of Code	Expected Output	Actual Output
Being able to see the scene in the game with a first-person perspective.	Main camera

GameObject.SetActive = true;	The player should be expected to see the hotel room when they load up the game. The player should not be able to see a player avatar.	The player sees the hotel room when they load up the game. The player did not see a player avatar.
Turning the head to look inside of the 3D environment.	Main camera

Steam VR API - Vector3 & Quaternion of main camera follows the HTC Vive head movement.	When the player turns to look in the 3D environment, the camera should move along with their head.	When the player turns to look in the 3D environment, the camera moves along with their head.
Picking up objects via the triggers on the VR wand controllers.	Steam VR API

Interaction.component(); 	When the player hovers their virtual reality hands over an object, they should be able to pick it up by holding the right trigger.	When the player hovers their virtual reality hands over an object, they are able to pick it up by holding the right trigger.
Throwing Objects by releasing picked up objects.	Steam VR API

Interaction.Component();

Throwable.Component();

Rigidbody.Component();	When the player picks up an object, they should be able to throw the object. The object should then be affected by gravity and a gradual decay in velocity.	When the player picks up an object, they can throw the object. The object is  affected by gravity and a gradual decay in velocity.
Teleporting around the scene using the track pad.	Steam VR API

Teleporting.gameObject();

Teleport Area.Component();	When the player presses the track pad, an arched targeting system should shoot out of the VR wand controller. When they aim and release the track pad at a blue highlighted square on the ground, they should be teleported to that spot.	When the player presses the track pad, an arched targeting system shoots out of the VR wand controller. When they aim and release the track pad at a blue highlighted square on the ground, they are teleported to that spot.
