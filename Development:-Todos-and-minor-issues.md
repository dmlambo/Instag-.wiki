Before I start opening issues, this will serve as a soundboard/whiteboard as development moves past MVP. 

# Bugs

* ScrollView doesn't scroll out of the way. 
* FAB doesn't show up on iOS. Maybe ScrollView needs a minHeight?

# Todos

* Change FAB to ghosted section
* New sections shouldn't be added if the user backs out
* Utility buttons need more thought. Might just be an icon issue. (apparently ellipses test poorly with people!)
* Refactor/Cleanup (if you have nothing else to do!) 
* Unify AsyncStorage, and show the loading screen (or block ui some other way) until the Promise is realized.
* Hook up Select Above/Below, and maybe add a default option to make it select upwards.
* Add Undo button to dock
* Add Stack navigation to settings?
* Take a crack at better themeing
* Change Readme to something that means something.
* In using it briefly, it seems like an easy way to discount tags is in order. Segmentation is cumbersome, since there's no easy way to move trees around.
* Some way to show there are children.
* Consider moving to AppBar.
* Try out MobX for state management!