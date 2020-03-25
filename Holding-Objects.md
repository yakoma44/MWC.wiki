The way holding objects works is through 2 variables. 1 variable on the player (or enemy?) named holding which is meant to store the instance ID of the object it is holding and the 2nd variable on the object which has a boolean value that indicates if it is currently being held or not.
In its current iteration in the player's step event, when the run button is being held down, you will see the following code:

`if(holding==noone)
		{
			holding=collision_rectangle(x,y,x+16,y-8,obj_shell,false,true);
		}`
This sets the holding variable to the instance ID of the object within the grab box. An issue to resolve later is when there are multiple objects that the grab box can potentially collide with.
Upon release, the following code is performed:

`if(holding != noone)
		{
			holding.vx += vx;
			holding.isHeld=false;
			holding=noone;	
		}`


In its current iteration, the object the player is holding directly inherits the player's current X Velocity and the object in question has its isHeld variable set to false before setting the player's holding variable to noone.
At the end of the player step event AFTER the player has updated their location, the object they are holding then follows:

`scr_updateLocation();
if(holding != noone)
{
	with(holding)
	{
		x=obj_mario.x+(12*obj_mario.image_xscale);
		y=obj_mario.y-4;
		isHeld=true;
	}
}`


In the object itself, the key function is in its END STEP event. The reason is to ensure that the player updates before the object does. The main thing to note is that it checks if its isHeld variable is true or false to decide if it should run its collision loop or not.

`if(isHeld=false)
{
	if(onGround != true)
	{
		vy=Approach(vy,vyMax,0.1);	
	}
	scr_updateEnemyLocation();
}`