# The Great List of Features
## Client (Desktop)
### Song management
- [x] display of the songbook
- [x] add and edit songs
- [x] rename, delete and manage songs
- [x] regenerate collection from song files
- [x] easter collection support
### Import and Export
- [x] save songbook locally to `.zip` file
- [x] load songbook locally from `.zip` file
- [ ] save songbook remotely (planned for Alpha)
- [ ] load songbook remotely (planned for Alpha)
- [x] export to `.pdf` file
### General
- [ ] command line interface for basic tasks like exporting/importing
- [ ] Script management framework (Lua or Python) [Deprecated]
- [x] Master VCS window to directly interact with remote server API endpoints
- [x] secure authentication token vault
- [x] option to add a frontpage to the songbook
- [x] option dynamic generation of a songlist/table of contents
- [ ] Song Mark-Up Language for abstraction over HTML
## Server (Remote)
- [x] configurable homepage
- [x] online preview of the songbook
- [ ] easter collection support (planned for Alpha)
- [ ] backup/restore system with options for automation (planned for Alpha)
- [x] basic token authentification for sensitive operations
- [x] accept load requests from the clients and respond with the requested data (remote pull)
- [x] accept save requests from the clients and update the data accordingly (remote push)
- [x] allow to manage authentification tokens and backups through the API