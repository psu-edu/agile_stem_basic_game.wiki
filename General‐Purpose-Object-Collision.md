The ObjectCollision script can be placed on any object as a general purpose script for calling a method if an object touches this object. It should be noted that since this script is general purpose it is recommended for speed performance to make specific scripts based off of this one depending on what collision you are checking. 




There are a few parameters that should be utilized.

CollisionObjects: The objects that you want the collider to check for.

ScriptObjectWithMethod: A MonoBehavior Script with an Object in which the method you want to be called is.

OnCollisionMethod: The name of the method to be called within this MonoBehavior script.

TimeUntilMethodCall: How long of a delay until the method is called

AllObjects: Whether you want all objects to be checked for collision instead of just the objects within the CollisionObjects array.

CollideOncePerObject: If you want repeated collisions of an object to only count once or multiple times NOTE: this does not work well with clones of an object.
