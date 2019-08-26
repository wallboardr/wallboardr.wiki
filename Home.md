# Wallboardr

I know the 'r suffix is cliché, but it felt right for this. This is a place for the documentation of this system once I have written it. However, at the moment, I will try to give you an idea of what I'm planning.

## Features

* Create multiple boards per installation.
* Administrator can create maintainer user accounts
* Administrator and maintainer can edit all (or some) boards
* Each board has its own display URL.
* Each board can rotate through multiple screens
* There are different types of screens:
    * Local message screens. Set news type messages or announcements directly with the admin area. May provide ability to upload images.
    * Remote data screens. Can access a remote data source (just JSON initially) and map the data in some pre-defined ways. 
    * May provide a template system for more control, and multiple widgets per page may be possible.
    * Remote proxy screens. Basically, you can specify a URL and optionally a class or id from that page to extract from that URL and display. The system will try to display the information as large as possible, but some style information can be added.
    * more in the future?
* Each screen has properties, which default from the board, which in term default from global options
    * number of seconds to display
    * how often to reload remote content
    * transition effect (probably pretty basic to start with)
* Screens can be shared or specific to a board.
* Two user types: admin and editor

## Admin tools / abilities

* Register new users as either an admin or editor
* Assign editors to boards
* Create new boards
* Anything an editor can do but with all boards

## Editor tools / abilities

* Edit existing, assigned board properties
* View screens assigned to a particular board
* Create new screens for a board
* Edit screens (board specific, or owned by them)
* Reorder screens
