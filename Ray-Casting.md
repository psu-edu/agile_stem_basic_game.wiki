In order for the user to interact with the world, there is a ray casting system set up. 

The RayCaster script is attached to the player's camera and sends out a ray whenever the player clicks in the direction that the camera is looking. 

The RayReciever script can then be attached to anything that the player can interact with. This script requires two parameters to be given. The first is a monobehavior script attached to an object. The second is the name of the method within the monobehavior script that you want to be called. This allows for any method to be called within any object when the ray caster interacts with this ray reciever.