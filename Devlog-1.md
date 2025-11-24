# DEVLOG 1

## What we got done.

Ping focused on creating the system for block spawning and the order system. For the blocks spawning, we decided to use a bag so that it's random, but still gives the player one of each type. The delivery zones all request 2-4 random resources and will be completed once the player brings the correct blocks to the delivery zones. 

Lucas focused on creating the player movement and grab mechanics. We decided to use a grappling hook like tongue to grab the blocks and will send the blocks out when you let go of the grab button. The jump is also variable based on how long the player holds down the button. When you grab onto a block that is heavy, it will launch the player towards that block like how a grappling hook would.

## Next steps.

The next things that we will start to do are implement the shop/upgrades and make the game run in waves. We will also make tweaks to the movement and start getting polish and juice into the game. We will also experiment with block types that change how you have to think about organizing the level.

## Paired programming.
<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/f9da805e-baa0-4590-9a21-49c73eea001b" />

We worked on the grab and holding box mechanics together! I was navigating Lucas into writing out the script to set the block that the player grabbed as a child so that it could keep track of which block it was currently holding. At first the game used a grab system that was checking directly next to the player, so I had Lucas use the Hand object's transform to check if there was a block that the player was selecting. Then when the player held the input key, they would be grabbing the block and the block would go to where the hand's transform is. When the player releases the key, the block will get thrown in the direction the player is facing! Lucas took this script and modified it later to create the tongue system that we have now.