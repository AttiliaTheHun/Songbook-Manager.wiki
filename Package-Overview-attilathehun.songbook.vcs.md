`package attilathehun.songbook.vcs`
# Package Overview
This package contains classes of the Version Control System. It is used for remote data saving/loading.
## Classes
### Client
This class is used for creating premade HTTP requests. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/desktop/src/main/java/attilathehun/songbook/vcs/Client.java)
### IndexBuilder
This class generates indexes for differences between the remote and the local version of the songbook. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/desktop/src/main/java/attilathehun/songbook/vcs/IndexBuilder.java)
### RequestFileAssembler
This class assembles files for the requests to the server. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/desktop/src/main/java/attilathehun/songbook/vcs/RequestFileAssembler.java)
### VCSAdmin
The VCS main class providing a simple access to the VCS. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/desktop/src/main/java/attilathehun/songbook/vcs/VCSAdmin.java)
### VCSAgent
The class used for monitoring changes between remote/local songbooks. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/desktop/src/main/java/attilathehun/songbook/vcs/VCSAgent.java)
## Subpackages
### attilathehun.songbook.vcs.index