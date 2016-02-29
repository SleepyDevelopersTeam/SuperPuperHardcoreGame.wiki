#Screen Transition Scheme
##Overall Scheme

![Fig.1](https://raw.githubusercontent.com/SleepyDevelopersTeam/SuperPuperHardcoreGame/master/ScreenScheme.png)

On the figure, red line is for two-sided transition, black lines are labeled with their direction.

##Screens Description
###Splash Screen
Shows an sdevteam logo for a while an then leads us to **Main Menu Screen**.

###Main Menu Screen
Here we have a background image and a few buttons, each showing a new screen (besides 'Exit'). Menu items:
- Play (leads to **Level List Screen**)
- Stats (leads to **Stats Screen**)
- Shop (shows **Shop Screen**)
- Options (leads to **Options Screen**)
- Exit (shows confirmation message and quits the game on success)
*__Warning:__ Main menu seems to be overloaded with items, m.b. should reorganize it*

###Level List Screen
Contains a **list of levels** we can choose one to play from. May show only available levels or all levels, where unavailable are marked as disabled. Also contains **Reset Progress** button, that (after confirmation) wipes all progress made (player's progress is stored in [[Profile|class-Profile]] class).
After selecting a level to play, screen changes to **LoadingScreen**.

###Loading Screen
Contains a loading bar for progress of loading level resources. Redirects player onto **PreGame Screen** as completed.