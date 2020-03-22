All that is needed to get started with adding tracks is use of the obj_track_node object. Each one of these objects represents a point in a room for an object to travel to. Multiple nodes can be created to make a series of paths for any object to travel along. 

It is very important to have all nodes created in their own instance layers in the room. This is because in the code for calculating these paths at run time, every object in a layer is checked and assumed that they are a obj_track_node object. If it was put in a layer with many other objects like walls then the room could take long to load (the game should run fine afterwards, as it is only run one time). 

The most important part of setting up the nodes is initializing values for each of them. For this, you will need to go into the rooms and for each obj_track_node set up a Creation Code script for each of them. Each node will need its own properties to work correctly and for the scripts to understand which nodes should be attached to which other nodes. There are two main variables to accomplish this.

group_id establishes which nodes should be part of the same path. Any node with the same group id will be bundled together for this, and each group of nodes should have a specific ordering. All groups should have a "master" node, which brings us to...

order_id. This determines the ordering of the nodes in the same group. A value of 0 means it's a master node and it will be in charge of setting up the path and for checking if any instances are on it. Right now an object has to be in contact with this master node in order to be part of its track in the room. For each node after the master node, this order_id value should go up by 1 and share the same group_id as the master node to be part of the same path.

There are also some other variables that could be set for the master node to change the properties of the path behavior.
track_loop: Whether the loop is closed. If true, the object on the track will go back to the master node once at the end of its track
tracking_speed: How fast the object that is on the track should move
path_end_action: What should happen when the object hits the end of the track. There are a few keywords that can be used as options:
* path_action_stop: the object stops at the end of the path
* path_action_restart: the object jumps back to the start of the path
* path_action_continue: the object goes along the path again, starting where it ended
* path_action_reverse: the object goes backwards to the start, then forwards to the end, etc. (default)

If you want special behavior for objects to escape the track, there is an example of this working for the obj_crusher object. Essentially, if an object is on a path, that path can be stopped prematurely by calling `path_end();` in the instance's code. Note that it may keep its `direction` property based on which direction it was moving on the path when it was stopped, and may need to be reset depending if your code uses that for anything.

