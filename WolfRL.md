At the moment my time, and by extension this repo, is dedicated to DoomRL mods.  Chief among them WolfRL, which is exactly what it sounds like.

WolfRL has been caught between versions for about three years, unable to run on 0997 and thus only really usable by those with source access.  Now that DoomRL has been open sourced YOU TOO can play this half finished mod which will hopefully become complete by say the time Jupiter Hell rolls around.  I *do* happily accept play testers, coders, etc. etc. into my coven although right now I'm worried more about things working instead of balance.  There are a few engine features I'd like before worrying too much about that.

To play WolfRL:
* Get the latest DoomRL working on your machine of choice
* Grab this repo, or at least the WolfRL.module folder
* Copy everything in that folder, overwriting sound and music and graphics and lua scripts, you name it.  There's no support for full on TCs yet so we are REPLACING the DoomRL resources with our own.
* Edit your config file to point to the new wolfmusic and wolfsound files.
* Run DoomRL in godmode.  That'd be "doomrl -god" or "doomrl -console -god", depending on your preferences.  Running in god mode does a lot of things such as enable the debug console, let you cheat in engine breaking ways, and--most importantly--it loads Lua scripts DIRECTLY instead of rooting around the doomrl.wad and core.wad files.  This saves you the rather annoying step of having to BUILD those.
* Marvel at what man has wrought.

Enjoy.  Better yet, crack open an editor and help out.  I can usually be found on #chaosforge on irc.quakenet.org, as well as on the chaosforge forums and here on github.