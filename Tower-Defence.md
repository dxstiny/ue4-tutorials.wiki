This project was created with Unreal Engine 4.26.1. The project may not be fully compatible with future or previous versions of the Unreal Engine.

For this tutorial, I am using an empty game template using blueprints.

# Adding The AI
Create a blueprint class with the character as the parent. I have called it "BP_AI", but you can call it whatever you like.
Add a sphere component, to see it later in-game, of course, you can also use any other mesh.
Add a delay required for the AI to find its navigation network (which we will implement later) and add a "Get All Actors Of Class" node, leave the Actor Class empty for now. Get the first element and add it as a target actor to an "AI Move To" node. Your blueprint should now look like this:

![AI Begin Play](https://github.com/dxstiny/ue4-tutorials/blob/main/github-ressources/tower-defence/aiBeginPlay.png)

We will implement the damage taken later on.

# Spawn
Let's spawn our AI now. Create another blueprint class and choose the actor as the parent. I have named it "BP_Spawn", but again the name does not matter.
To simplify our program, create an event and call it using a looping timer. To keep our blueprint customisable, I made the timer's time a visible (float) variable.
In our custom event, enter a Do N node that allows us to limit the number of spawned AIs to a custom number. In the Do N, call "Spawn AI From Class" and select the blueprint you created earlier. Your event diagram should now look like this:

![Spawn](https://github.com/dxstiny/ue4-tutorials/blob/main/github-ressources/tower-defence/spawn.png)

# End
Now let's create our end, to do this create a blueprint actor class again. This time add a capsule collision component. In the BeginOverlap event, check that the other Actor is the AI by casting to your AI blueprint. Hide it in the game and call a function 'Take Damage'. In this function, you basically decrease the value of your health variable and check whether the game is already over or not. After you have taken damage, back in the EventGraph, destroy the AI with the DestroyActor function.

![End](https://github.com/dxstiny/ue4-tutorials/blob/main/github-ressources/tower-defence/end.png)
![End](https://github.com/dxstiny/ue4-tutorials/blob/main/github-ressources/tower-defence/end-takeDamage.png)

You can now also select the End Blueprint in your AI Blueprint (in the "Get All Actors Of Class" node).

# Testing AI Movement
Our AI should now be able to move from start to finish, once you have added a Nav Mesh Bounds Volume to your map you can toggle the visibility of the good areas detected by pressing "P".
Now add your spawn end blueprints to your level and start the script.
But don't forget to set the spawn variables ;)

# Adding Towers

## Missiles / Shots
Let's start first with the shots that our turrets will shoot at the AI.
Create an Actor blueprint class and name it 'BP_TurretShot', or whatever you prefer. Add any mesh component to it (e.g. a bullet) that will be visible as a shot. Next, add a 'Projectile Movement' component to your blueprint. Adjust the setting as follows:

- Initial Speed: 250
- Max Speed: 500
- Projectile Gravity Scale: 0
- Is Homing Projectile: true (checked)
- Homing Acceleration Magnitude: 13000

you can tweak these settings later on

It is time to add two variables. One is called "enemy" and is of type "BP_AI" (or whatever you called it). Activate "Expose On Spawn" and make it public.
The second variable will be called "DamageToEnemy" and is a float. Check "Expose On Spawn" and make it public as well.
Then, in our "Begin Play" event, add a branch and check, if the variable "Enemy" is valid. If so, set the Homing Target Component of the projectile movement to "Enemy"'s capsule component, like this:

![Shot](https://github.com/dxstiny/ue4-tutorials/blob/main/github-ressources/tower-defence/shot.png)

## The Tower
Create an actor blueprint and call it "BP_Tower". Add some static mesh that's going to represent your tower later. Add a capsule collision, this capsule collision will be the range of your turret, make it as big as you want. To see the area, let's create a cylinder with scale z = 0, scale the x and y values so that it matches the capsule collision's range.

### Creating the Material For the range
Create a material and call it "M_Area". Switch the blend mode to "Translucent". Add a "Constant 3Vector" to your material graph (right click and search or left click while pressing [3]) and select any colour. Connect it to the "Base Color" pin. Add a "Constant" to your material graph (right click and search or left click while pressing [1]), select any opacity between 0 and 1 and connect it to the Opacity pin. You now successfully created a basic material.

![M_Area](https://github.com/dxstiny/ue4-tutorials/blob/main/github-ressources/tower-defence/m_area.png)

### Continuing our tower
- Set the cylinder's material to "M_Area" and don't forget to set the collision preset of the cylinder to "NoCollision".
- Add a "Scene" Component. This will be the spawn locations for our shots / missiles that we created earlier.

### Making it shoot
- Add two (public) visible variables of type float called "ShotCooldown" and "Damage".
- Add a boolean variable and call it "CanShoot".
- Add a variable called EnemiesInRange and make it type "BP_AI" (object reference). Make it an array by pressing on the icon right of the Variable Type dropdown in the "Details" panel. This variable will store all enemies in our range that can be attacked.
![Turret Variables](https://github.com/dxstiny/ue4-tutorials/blob/main/github-ressources/tower-defence/turretVars.png)
- Add a "Begin overlap" event to the capsule collision, by casting "Other actor" to "BP_AI", we check, whether the other actor taking part in the collision is actually an enemy. If so, we add the enemy to our "EnemiesInRange" array.
![Turret Begin Overlap](https://github.com/dxstiny/ue4-tutorials/blob/main/github-ressources/tower-defence/turretBeginOverlap.png)
- Add an "End overlap" event to the capsule collision, and cast it to "BP_AI" as well. On success, we remove the enemy from our "EnemiesInRange" array, as he is now out of range.
![Turret End Overlap](https://github.com/dxstiny/ue4-tutorials/blob/main/github-ressources/tower-defence/turretEndOverlap.png)
- Add the custom "Shoot" event. It takes a "BP_AI" object reference as input.
  1. Check for the variable "CanShoot".
  2. If true, "SpawnActor from class" and select "BP_TurretShot" as its class. You should now be able to see the two custom pins "AI Enemy" and "Damage To Enemy"; connect the respective variable/input argument to it.
  3. Set the variable "CanShoot" to false
  4. wait until the (set via a public variable) cooldown finished
  5. Set the variable "CanShoot" to true
![Turret Shoot](https://github.com/dxstiny/ue4-tutorials/blob/main/github-ressources/tower-defence/turretShoot.png)
- Add an "Event Tick" event. Check if the length of "EnemiesInRange" is greater than 0 (if at least one enemy is in range) and call the event from the previous step. Connect "Get" "EnemiesInRange" at index 0 to the input argument.
![Turret Event Tick](https://github.com/dxstiny/ue4-tutorials/blob/main/github-ressources/tower-defence/turretTick.png)

# Creating an example level
1. Create a new "Default" level.
2. Add the spawn blueprint to a location of your choice.
3. Add the end blueprint to a location of your choice.
4. Add some towers
5. Modify the public variables from the details panel. (don't forget to set the spawn quantity and delay)
6. Enjoy ;)

# Summarising
If you've done everything correctly and I documented everything correctly, you should now have a simple tower defence game already.
If not, feel free to create an issue so that I can try to help you.