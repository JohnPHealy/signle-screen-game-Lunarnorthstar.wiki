# Creating My Level


## Concept
![Sketch](https://github.com/Lunarnorthstar/TextGames/blob/main/thumbnail_ImageSketch.jpg?raw=true)

I began with a concept sketch. I was not sure what direction I wanted to go, so I kept the sketch simple. I knew I wanted to create a level with objects that move the player. At first, I considered some sort of maze. After much consideration, I decided to sketch something with more player choice instead, rather than planning a maze with only one path to the exit. 

## Whiteboxing
![WhiteBoxing](https://github.com/Lunarnorthstar/TextGames/blob/main/2DLevel_Whitebox.png?raw=true)

After completing my sketch, I whiteboxed my level, using a tilemap and basic square sprites for my moving areas. The whitebox differed slightly from the sketch as I found the moving areas--especially the upward-facing ones--made it difficult to control the player. As a result, I lowered the number of moving areas and simplified the way they connected platforms.  

## Heatmapping
![Heatmapping](https://github.com/Lunarnorthstar/TextGames/blob/main/2DLevel_HeatMap.png?raw=true)

Once the whitebox was complete I decided I was going to make my game into a collection game (similar to Pac-man). I placed down some objects and used a trail as a heat map. I used the heat map to show where I had been, looking for areas that were not used as much. This information let me place collectable objects in ways that would better utilize the map I created. Overall this step helped me make a more engaging map and level, as well as detect areas that my players had difficulties with. 

## UI and Improvments
![Edits](https://github.com/Lunarnorthstar/TextGames/blob/main/2DLevel_Whitebox_ImprovementsAndUI.png?raw=true)

After heatmapping, I focused on tweaking and improving the feel of the level. I changed the size and placement of the moving areas, edited the length of some of the platforms, and tweaked the strength of the left and right facing moving areas. Then I added in a sprite for my player and made sure that my player would face the direction he was moving. Once the player was finished I started giving functionality to my collectable objects. I began by making the player able to collect the objects, then added UI and a functioning score. I also added a pause menu to the game.

# Playtesting

When my game was playtested I received two strong threads of complaints. Almost unanimously the playtesters said that the movement was difficult to control, with feedback such as "Dealing with the slightly hypersensitive movement (especially jumping) was the most frustrating moment or aspect of what I just played".

In addition, many playtesters also added that they wished the level could be bigger with more challenges. One playtester summed it up nicely saying "If I could change anything I would want a bigger map or a way to lose points so I can challenge myself".

In response, I expanded the level and added more obstacles--Including an obstacle that can reduce your score.

## Applying Feedback

![HeatmapFeedback](https://github.com/Lunarnorthstar/TextGames/blob/main/Feedback_Heatmap.png?raw=true)

Once the level was expanded as per the feedback, I had to place down more collectable objects in order to flesh out the new sections of the map. To do this I employed my heatmap once again. 

## Finishing the Edits

![Feedback Employed](https://github.com/Lunarnorthstar/TextGames/blob/main/Feedback_Level_Extension%20.png?raw=true)

After the level was fully fleshed out with collectable items I tweaked the new portions of the map. It was imperative that the new player controls (especially the jump) still allowed players to navigate all sections of the map. 

In addition to the visual edits, I also edited the force of the moving areas to better complement the player's new controls. Lastly, to add more variation to the level I added larger and more valuable collectable items.

## Goals

The playtesters also brought up some interesting ideas that I wanted to add to my level; such as a collectable item counter that could be used to display how many items are left to collect, as well as an ending screen that would be triggered once all the items were collected. 

After a lot of effort I finally began to grasp the code, and was able to create a collectable item counter. It was simplistic, with the number of items hard coded in, however it functioned as needed. 

Unlike the collectable counter, the ending screen proved to be too difficult for me to easily achieve on my own, so instead of spending copious amounts of time attempting new mechanics, I decided to spend that time polishing what I had. 

If I were able to create my ending screen, it would have looked something like this

![Ending Screen](https://github.com/Lunarnorthstar/TextGames/blob/main/Goal_Screen.jpg?raw=true)

It would need to display a final score based of the current score variable, as well as give the player an option to play again and restart the level for an attempt at a better score.

## Final Sprites and Edits

![Final Sprites](https://github.com/Lunarnorthstar/TextGames/blob/main/Final_Text.png?raw=true)

To finish my level I added in the final sprites. I also took some time to adjust the placement and size of the moving areas slightly. At this point, I also adjusted the camera zoom and transition to give the level a polished feel.
