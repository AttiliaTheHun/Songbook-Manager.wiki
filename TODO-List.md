# TODO List
## Planned Features
- When saving remotely, notify about remote data overwrite
- When loading remotely, notify about local data overwrite
- ~~Implement all promised [Keyboard Shortcuts](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/Keyboard-Shortcuts)~~
- Reimplement Exporting as a Plugin with more options of obtaining the PDF
## Bugs Under Supervision
- ~~Collection editor does not display song urls~~
- When you create a new song which is currently being shadowed and you are on the last page of the songbook, refreshing does not destroy the Shadow and show the real song
- Code Editor does not allow you to type and needs to be minimized and maximed again for some reason
- Output PDF does not have the `frontpage.png`
- Creating Zip archives is corrupted
## Improvements
- Exporting could utilize multithreading = HTML and PDF segments can be created simultaneously on multiple threads, final joining can be done one a single thread
- ~~Handle song being deleted when it has an editor window open~~
- ~~Only one editor window per song to prevent data loses~~
- ~~Use JavaFX over Swing~~
- ~~Utilise [Key Binding API](https://docs.oracle.com/javase/tutorial/uiswing/misc/keybinding.html) instead of listeners~~
- Learn to do and implement unit testing
## Ideas
- Plugin Manager window 
- Setting Manager Window
- Scripts are marked fro removal as the Export will be done in Java once again, but maybe we could save the infrastructure, improve it and in the future for example have a simple script manager that will manage some handy Python scripts or idk