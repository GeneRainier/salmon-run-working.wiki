The following page is a list of all of the scripts within the game and what their general purposes are. Functions that are more complex and require a more complex description are also compiled so that it is easier to look through the Salmon Run Code at a glance or to figure out where certain processes are handled. This page is organized by Folder -> *Individual Script* -> Description and additional functions.  

## Debug  
*DebugReload* - A simple script that allows the current Unity scene to be reloaded by pressing a single button.  

*DrawArrow* - A script that draws arrows for the Vector Field Pathfinding used in a previous version of Salmon Run. 

## Filters (as in scripts that filter which fish get through)  
*FilterBase* - A script containing the class information for a filter type object. These are objects that fish pass through as they swim that may keep them from progressing, such as a dam.  

*Dam* - Script for the functions of a dam. This includes drag-and-drop placement of the dam, Base class (FilterBase) implementation of abstract functions, and addition of a ladder to the dam.  

*DamLadder* - Script for the functions of a dam ladder. There are a few types of dam ladder within the game, but each has a different set of pass rates for each size of fish. All of these pass rates are generally better than the base rates of a dam on its own. Unlike Dam, this is not derived from the FilterBase class, so it does not implement those abstract functions.

## Fish  
*Fish* - Monobehavior Class that controls a single fish. Every fish that spawns in the game has this script attached and it includes various items such as the total energy of the fish, movement and rotation speed, and references to other fish classes like a FishGenome.  

*FishGenome* - Script that defines a basic genome for a fish to possess. This genome handles both the fish's biological sex and the fish's size.   

*FishGenomeUtilities* - Script with a series of utility functions mainly aimed at creating a new generation of fish at the end of each round. Also has functions for getting every fish of a particular type (small, medium, and large) and returning them as a list.  

*FishPrefabConfig* - A script that determines which fish should be spawned in based on the results of the FishGenomeUtilities functions. Given a list of fish to spawn in, this script will determine which Unity project prefab matches each fish's genome so each fish has the correct appearance.  

*FishSchool* - Script that manages commands and calculations for the entire, current fish population. This includes spawning in fish using the FishGenomeUtilities functions and the FishPrefabConfig script, commanding every fish to move, and updating / removing fish in the event they have been caught or have died.  

*Population* - Script that keeps a list of the latest population of fish each round by emptying the list from the prior round that remain and filling the list with what fish have been spawned by the FishGenomeUtilities script functions.  

*RandomizeColor_Interval* - Script that randomly assigns various colors and appearance features to fish.  

## GameState  

## Managers  

## Other  

## OutfitPresets  

## Placement  

## Static Scripts  

## Towers  

## UI (User Interface)  

## Upgrading  

## Utilities  

## VectorField  

## Miscellaneous Scripts (Scripts not currently stored in any sub folder)
*FishPath*  

*FishTrajectories*