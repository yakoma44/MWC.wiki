Momentum inheritance is what allows the player to both stand and jump on a moving platform without it sliding underneath them.
For this to work, this requires 2 variables of the platform's speed in the player object's create event:
prevPlatSpd=0;
currentPlatSpd=0;

The current platform speed variable is set in the player's step event by getting the specific instance the player is colliding with that they need and setting it according to that instances momentum variable:
onGround = OnGround();
cUp		 = OnCeiling();

cLeft  = place_meeting(x - 1, y, obj_block); 
cRight = place_meeting(x + 1, y, obj_block);
if(cLeft xor cRight)
{
	var plat=instance_place(x+(cRight-cLeft),y,obj_block);
	currentPlatSpd=plat.momentum;
}

!!THE PLAYER CANNOT INHERIT MOMENTUM IF THE OBJECT DOES NOT HAVE A VARIABLE NAMED MOMENTUM
So what's important to remember is that momentum inheritance is not solely done through the player object and their scripts but also the object in question. Before looking into what's happening on the object's end, we need to see the rest of what we do with the platform speed variable we just set.

Momentum Inheritance continues in the Finite State Machine in the ground, wall and ceiling states. You will typically see a section of code that looks like this:
//Inherit Momentum from Moving Platform
vx+=(prevPlatSpd-currentPlatSpd)*-1;
prevPlatSpd=currentPlatSpd;

What's happening is that the player's velocity X value (not the y value because it hasn't been implemented yet) is being added to according to the difference of the previous platform speed from the current platform speed. Once the player's velocity is added to, the previous platform speed variable is set to the current speed variable. This is why 2 variables are needed otherwise you would constantly be adding to the velocity every frame, so holding the previous speed allows it to zero out. This allows the player to stay on a moving platform that accelerates or reverses speed.
KEEP THIS IN MIND!!!
the wall state is unique because momentum isn't inherited until the section of code where the player changes state. So the player in this state is not moving with the wall because of the wall's momentum adjusting its speed but because of the wall object itself is moving the player. 

Now we'll cover how the platform objects play a part in momentum inheritance. Platform objects only have 2 events; create and begin step. The momentum variable is what the player reads from. In the Begin step event is both how the collision with the player is handled and how the player is able to remain attached to the wall. The fact that this is in the Begin step event is to ensure that this occurs BEFORE the player object runs the code above which is placed in the Step event.

for(i=1;i<=abs(platformSpeed);i++)
{
	//Check if player in direction of movement
	if(place_meeting(x+sign(platformSpeed*dir),y,obj_player))
	{
		obj_player.x += dir;
	}
	
	x += sign(dir);
}
//Check if player attached to opposite side of direction platform moving and where platform used to be
if(obj_player.state=="Wall")
{
	if(!place_meeting(x-dir,y,obj_player) && place_meeting(x-(platformSpeed*dir+dir),y,obj_player))
	{
		do
		{
		    obj_player.x += dir;
		} until (place_meeting(x-dir,y,obj_player));
	}
}