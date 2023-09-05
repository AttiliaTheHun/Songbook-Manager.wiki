# Plugins
The songbook can be enhanced by a set of plugins that are included in the client installation.
### Frontpage plugin
The Frontpage plugin adds a frontpage to your songbook. The frontpage is an HTML file you are free to edit. You can find it under `/resources/templates/frontpage.html`. By default it is set to display the image stored under `/resources/assets/icon.png`, so you can either replace the image or completely redo the template to best fit your likings.
### DynamicSonglist plugin
The DynamicSonglist plugin creates a list of songs in the Standard Collection and adds it at the beginning of your songbook right after the frontpage. The list does not show inactive songs and is regenerated upon song name changes or removals.
## Plugin management
Currently there is only a little space to manage the plugins. In your `settings.json` file you can disable a plugin by setting its `enabled` property to `false`. You can re-enable by setting it to `true` again.

Enable Frontpage plugin:
```json
 "Frontpage": {
      "enabled": true
    }
```

Disable Frontpage plugin:
```json
 "Frontpage": {
      "enabled": false
    }
```

In the future, we may have a fully-integrated plugin manager inside the client with more options and of course more plugins.