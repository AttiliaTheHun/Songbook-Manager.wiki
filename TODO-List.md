# TODO List
## Planned Features
- When saving remotely, notify about remote data overwrite
- When loading remotely, notify about local data overwrite
- Implements all promised [Keyboard Shortcuts](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/Keyboard-Shortcuts)
- Preview PDF action and buttons
- View in Browser button
- Interwine Song name in the collection and the song file if enabled in settings
- Include the active status and the url into the HTML file so it does not get lost along with collection.json?<br>
Might be possible to use `<meta>` tags inside `<head/>` so this information does not get rendered.

## Bugs Under Supervision
- ~~Collection editor does not display song urls~~
- When you create a new song which is currently being shadowed and you are on the last page of the songbook, refreshing does not destroy the Shadow and show the real song
- Code Editor does not allow you to type and needs to be minimized and maximed again for some reason
## Improvements
- Exporting could utilize multithreading = HTML and PDF segments can be created simultaneously on multiple threads, final joining can be done one a single thread
- Handle song being deleted when it has an editor window open
- Only one editor window per song to prevent data loses
- Use JavaFX over Swing
- Utilise [Key Binding API](https://docs.oracle.com/javase/tutorial/uiswing/misc/keybinding.html) instead of listeners
- Learn to do and implement unit testing
## Other