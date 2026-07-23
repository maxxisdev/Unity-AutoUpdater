# unity-autoupdater
Automatic unity game updater/installer

Installer/updater for video games
(Made in Unity but will work with games made in any engine)

SETUP INSTRUCTIONS:

To make your game compatible, add a text file in your games "gamename_Data" folder called "ver.txt" and set it to the game's current version number (e.g 1.0.0)

And set these variables in the EventSystem object:
- downloadLink: raw pastebin link of a download link to the newest version of your game (eg. dropbox/google drive)
- currentVersionLink: direct link to the newest version number (e.g 1.0.0) of your game (eg. raw pastebin link)
- notesLink: direct link to your latest patch notes
- gameName: name of your game (can be inputted directly into Unity)

When you want to update your game, simply replace the downloadLink pastebin text with the new download link, change the currentVersionLink pastebin text to your new version number and update your notesLink patch notes.

The installer automatically sets the game's directory to the user's documents folder, but this can be easily changed.

Features:
- Customisable randomly selected background images on each startup
- Automatic and seamless updating with minimal effort on the developer and client's side
- Dynamic percentage indicator showing progress of the update or download
- Easy for users to reject updates by changing their games ver.txt file
- Patch notes page for developers to explain their changes
- Customisable game logo

Made in 2022