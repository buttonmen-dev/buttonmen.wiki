# Architecture of ButtonWeavers code and development process

This page is intended to give a high-level overview of the ButtonWeavers codebase, implementation, and development process, as an orientation for prospective developers, testers, and sysadmins.

## Code architecture

The ButtonWeavers implementation of ButtonMen is designed as a REST-ful (ish) database-backed webservice.  To that end, the pieces of the implementation are:
* **A database:** we use MySQL.  The database contains the full record of player state, game state, and game history.  All information needed to recreate the state of a BM site should be contained either in the git codebase or in the `buttonmen` database.
* **The backend engine:** the backend (BM engine) is written in PHP.  It is the layer which reads state from the database, performs all logical operations to move state forward (e.g. a player taking a turn in a game), and stores the new state back into the database.  All communication with the backend happens via the API.
* **The API:** the API is also written in PHP, and served by an apache webserver.  It defines all legal methods which players can use to talk to the site, and returns responses in a quasi-REST-ful JSON syntax.
* **The web UI:** the primary web UI at e.g. http://www.buttonweavers.com is written in JavaScript/jQuery.  It communicates only with the API, never with the backend or database directly, and uses API responses to assemble pages that players can see.  The job of the UI is to relatively naively display the information it gets from the backend when a user asks for a given page.
* **Alternate API clients:** since front-end/backend communication happens via API, in principle, there could be any number of UIs/clients.  Currently, we maintain a small python library that players can use to write python scripts which talk to BM, but there could eventually be other UIs as well.

A checked out copy of the buttonweavers codebase, e.g. from https://github.com/buttonmen-dev/buttonmen/ will contain these pieces in the following locations:
```
deploy/database: database schema and static contents
src/engine: the backend engine
src/api: the API
src/ui/: the web UI static pages and JS
tools/api-client/: alternative API clients we maintain
```

## Where the code is run

In principle, all you need to run the ButtonWeavers code is any sort of Apache, MySQL, PHP stack.  In practice:
* The production and development webservers, www.buttonweavers.com and dev.buttonweavers.com, run on Ubuntu, and are managed remotely by vagrant using puppet recipes which live in the codebase under deploy/vagrant/
* You can use the same recipes to run a test webserver using VirtualBox --- this setup is described in deploy/vagrant/, and works well on a Mac desktop, should work well on a Linux desktop, and does not work very well on a Windows desktop
* Under Windows, you can setup an AMP stack for testing
