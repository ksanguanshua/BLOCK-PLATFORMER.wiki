For this week, we worked on merging our two prototypes from week one. I focused mainly on the movement and the tongue while Ping focused on moving boxes around and the general game loop. But for this week, we worked on merging the movement and tongue mechanics to work with the box mechanics from before.

I had to modify the tongue script a lot in order to work with the boxes. In the first week, I made the tongue really about basic physics movement and moving the boxes around without much control, but now I had to make it much more precise in order to work with the box holding and throwing. Now instead of using a physics overlap circle to detect boxes in the vicinity, I used a raycast in the direction of the player's input to find the box that they are pointing to, to make it more precise. Then after that I make the box a child of the tongue tip and have it move with it until it gets close to the player, where it then becomes a child of the hand where the player can throw the box around.

I had a lot of issues with implementing the tongue, and the lerp. I wanted the tongue to have specific lerp animation but in the end I went with a basic lerp which makes it look a little lame, but it works! It was also hard to implement the animation of the tongue pulling the box. It sometimes just stuck to the tongue throughout the entire lerp which made it weird, and sometimes the player would let go of the grab button while pulling a box which would cause all sorts of problems. But in the end I figured it out, and I think the product is pretty good.

In the future, I want to add more mechanics to the tongue. I want to make it so that the tongue will pull the player to the box when the box is too heavy or it has something on top of it. It could make for more interesting gameplay. I also wanted to maybe make grappling hook mechanics with the tongue, allowing the player to swing across the room. This could be cool for an upgrade with the little shop areas and would make the gameplay more complex and nuanced.

Overall, good week :D.

Pair programming:
<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/0c7c7c30-6a84-4ceb-94f4-e6163c272832" />

I was the driver, and Ping helped guide me through her Player Controller script. I was able to implement some of the player control she had into the tongue script in order to work with my tongue mechanics. I later modified it so it could work perfectly with some of Pings methods!