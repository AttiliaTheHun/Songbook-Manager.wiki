# SongbookManager Wiki
SongbookManager is a simple program for creation and management of a printable songbook. The songbook is formatted using HTML, each song having a separate file. In ideal cases, one song fits one A5 page giving you an easy-to-use yet powerful tool to create and manage a songbook of your own, being able to quickly materialize it through printing.

If you are not sure whether this program is for you, you can try reading the [design notes](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/Design-Notes) to see what kind of problems this program is trying to solve. It is possible that there are better solutions for your needs out there. In the end, the universe is infinite!

The manager comes as a Java application that can do all the cool things we promised. However to enable some more features, you will need to configure a webserver the Java client will communicate with. The webserver allows you to save & load data from it, allowing collaboration between multiple people and also to remotely backup your songbook. Moreover as the songbook is being created in HTML, the webserver by default hosts your songbook over the HTTP protocol so you can easily share it with friends just by passing a URL address, no installation whatsoever (on their side)!

For a complete list of features see [the great list](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/The-Great-List).
## Features
- Song collection management, ability to add and remove songs as you need as well as to hide them from the songbook to save them for later
- Plugins to generate a songbook frontpage or a songlist page
- Simple built-in code editor for song HTML edits
- Easy export to a PDF file of chosen format (singlepage A4, dual-page A5, two-sided print preformated A5)
- Undemanding Version Control System for collaboration, backup and restore purposes
- Web preview of the songbook
## Requirements
- Basic understanding of HTML and CSS (you do not have to understand all the tags, just know how the languages taste)
- A Java or Windows compatible computer
- [Optional] A webserver with PHP support for the VCS and online preview
# This Wiki
# Documentation
- [Server Documentation](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/Server-Docs)
- [Client Documentation](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/Client-Docs)
# Other
- [User Guide](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/User-Guide)
- [Frequently Asked Questions](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/FAQ)
- [Troubleshooting](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/Troubleshooting)
- [Contributing](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/Contributing)
- [TO-DO List](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/TODO-List)
- [Submitting Issues](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/Submitting-Issues)