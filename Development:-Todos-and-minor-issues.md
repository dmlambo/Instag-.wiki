Before I start opening issues, this will serve as a soundboard/whiteboard as development moves past MVP. 

# Bugs

* Spaces entered in TextModel result in blank tags
* TextModal doesn't wrap, so entering lists is kind of annoying. 
* pasting doesn't work in TextModal
* ScrollView doesn't scroll out of the way. 
* FAB doesn't show up on iOS. Maybe ScrollView needs a minHeight?

# Todos

* Refactor/Cleanup (if you have nothing else to do!) 
* Unify AsyncStorage, and show the loading screen (or block ui some other way) until the Promise is realized.
* Finish Settings page; add hashtag limit
* Hook up Select Above/Below, and maybe add a default option to make it select upwards.
* Add Undo button to dock
* Add Stack navigation to settings?
* Take a crack at better themeing
* Change Readme to something that means something.
* In using it briefly, it seems like an easy way to discount tags is in order. Segmentation is cumbersome, since there's no easy way to move trees around.
* Some way to show there are children.
* Tag selection should be modal
* Consider moving to AppBar.
* Try out MobX for state management!