# Adding The AI
Create a blueprint class with the character as the parent. I have called it 'BP_AI', but you can call it whatever you like.
Add a sphere component, to see it later in-game, of course, you can also use any other mesh.
following [this](https://www.youtube.com/watch?v=68H7yg9lI6k) tutorial, you will get a BeginPlay Event like this:

We will implement the damage taken later on.

# Spawn
Let's spawn our AI now. Create another blueprint class and choose the actor as the parent. I have named it 'BP_Spawn', but again the name does not matter.
To simplify our program, create an event and call it using a looping timer. To keep our blueprint customisable, I made the timer's time a visible (float) variable.
In our custom event, enter a Do N node that allows us to limit the number of spawned AIs to a custom number. In the Do N, call "Spawn AI From Class" and select the blueprint you created earlier. Your event diagram should now look like this:

# End
Now let's create our end, to do this create a blueprint actor class again. This time add a capsule collision component. In the BeginOverlap event, check that the other Actor is the AI by casting to your AI blueprint. Hide it in the game and call a function 'Take Damage'. In this function, you basically decrease the value of your health variable and check whether the game is already over or not. After you have taken damage, back in the EventGraph, destroy the AI with the DestroyActor function.
