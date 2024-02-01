# TODO List (Desktop)
## Planned Features
- When saving remotely, notify about remote data overwrite
- When loading remotely, notify about local data overwrite
## Bugs Under Supervision
- When you create a new song which is currently being shadowed and you are on the last page of the songbook, refreshing does not destroy the Shadow and show the real song
- Code Editor does not allow you to type and needs to be minimized and maximed again for some reason
## Improvements
- ~~Exporting could utilize multithreading = HTML and PDF segments can be created simultaneously on multiple threads, final joining can be done one a single thread~~
- ~~Handle song being deleted when it has an editor window open~~
- ~~Only one editor window per song to prevent data loses~~
- Implement unit tests
- Test Exporting using Chromium browser
- Test exporting on Linux
- Actually test the whole thing on Linux
- Fill more pages in the wiki
- Take care of licensing stuff
- addSongDialog() input verification
- save settings more often
- fix plugin loading
- implement NodeJS and Puppeteer stuff for last-resort exporting
- make sure BIND_SONG_TITLES setting has effect
- make it so that DynamicSonglist does not generate so often, simply Environment.refresh() when its source collection cahnges
- implement some kind of secure token vault and figure out which class handles the tokens and stuff

## Ideas
- Plugin Manager window 
- Setting Manager Window
- Scripts are marked for removal as the Export will be done in Java once again, but maybe we could save the infrastructure, improve it and in the future for example have a simple script manager that will manage some handy Python scripts or idk