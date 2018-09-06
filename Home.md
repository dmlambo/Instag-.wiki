# Instag: Hashtag manager with an emphasis on Instagram
Instag is a simple React Native powered application for Android and iPhone. Its raison d'etre is primarily to learn React Native, though having used Instagram for a few months now, it does solve a single recurring problem, namely the combination of a 30 hashtag limit, and the inability to copy text from a failed comment.
## Purpose
To enable individuals to store and categorize sets of hashtags with a simple wizard style app. Furthermore, it reduces the number of taps and interactions required to fulfill, but not overshoot the 30 hashtag limit on Instagram. 
## Non-Purpose
Instag does not serve to increase your popularity, make you money, or make any promises whatsoever. It will not be pre-loaded with common hashtags (though sharing lists may be a worthwhile feature). 
## Initial Design (Subject to revision)
The user is presented with a treed list of categories, which offers two modes of interaction: modification, or selection. While selecting, the user can also choose to modify a given list of hashtags. When selection of hashtags is completed, the user is presented a second page where the number of hashtags is always present, and a simple interaction model is used to add or remove hashtags. If the user continues from this next page with more than 30 hashtags, the option to copy the first 30 is presented.
## Stretch Goals (AKA Scope-creep)
* Barring Instagram API limitations, the ability to find related hashtags could be added.
* Post compose mode, which gives visual hints as to where line breaks and ellipses will appear. (Think 'Swipe Left <-')
* Sharing lists, and/or storing lists.

