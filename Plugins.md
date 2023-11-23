# Plugins
The Songbook Manager comes with a number of preinstaled plugins that enhance the songbook:
* [Frontpage plugin](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/Exporting/_edit)
* [Dynamic Songlist plugin](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/Exporting/_edit)
* [Export plugin](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/Exporting/_edit)
* [AuthorAlignCenter plugin]() (SOON:tm:)
### Frontpage plugin
The Frontpage plugin adds a frontpage to your songbook. The frontpage is an HTML file you are free to edit. You can find it under `/resources/templates/frontpage.html`. By default it is set to display the image stored under `/resources/assets/icon.png`, so you can either replace the image or completely redo the template to best fit your likings.
### DynamicSonglist plugin
The DynamicSonglist plugin creates a list of songs in the Standard Collection and adds it at the beginning of your songbook right after the frontpage. The list does not show inactive songs and is regenerated upon song name changes or removals.
### Export Plugin
One of the core features of the Songbook Manager program is to create a printable PDF of the Songbook. This feature has been implemented as a plugin to give the user more space for its configuration. Currently you can name the output files for each export option and choose how many threads will be utilised for the conversion. Note that a higher number does not necessarily mean faster export. For more information see [Exportting](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/Exporting).

**Export settings:**
```json
"Export": {
      "enabled": true,
      "conversionThreadCount": 20,
      "defaultExportFileName": "DefaultExport.pdf",
      "printableExportFileName": "PrintableExport.pdf",
      "singlepageExportFileName": "SinglepageExport.pdf"
}
```
## Plugin management
Currently there is only a little space to manage the plugins. In your `settings.json` file you can disable a plugin by setting its `enabled` property to `false`. You can re-enable by setting it to `true` again. Some plugins may have other settings that should be covered along with the plugin introduction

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