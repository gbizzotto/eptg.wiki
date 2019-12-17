EPTG helps you organize your files. It allows you to tag files and search for tags later.

The typical use case is for pictures. Pictures of people, places, trips, things. But you could use it for some other kind of files like audio samples, videos, pdf files or other documents, sketchup models...

# How to use
Open EPTG and use the menu to open a folder where you files are a mess.
Wait for EPTG to scan the folder, then start tagging away. Put names on pictures of people or places, year of creation, whatever will help you find your files by tag later. If you appear on a picture, tag it `me` or with your name. If john appears on a pic, tag it `john`. If it's on a trip to cuba, tag it `cuba`.

### Search

Once you've tagged a bunch of files, you can search for tags, which act like traits. You can, for example, look for "me" to find all pictures of you appear in. If you want all the pics of you and john in cuba, search for `me john cuba`, or `me and john and cuba`.

If you search for `me and cuba`, all the pics you are in will show up, including pics where john is there, too. If you want only the pics you're alone in cuba, try `me and cuba and not john`, or `me and cuba and !john` (coders will get it).

### Tagging tags
If you also went to india and tagged pics and vids with `india`, you might one day want to get all the pictures you have of all your trips. Insead of tagging each picture with `trip`, go to the `Tags` tab and tag both `cuba` and `india` with trip.

Presto you can now search for `trip`.

In the same fashion, try tagging coworkers' tags with `work`. If susan was a coworker, tag `susan` with `coworker` plus the name of the company and that tag with `work`.

You just can't tag a tag with itself, or tag `work` back with `susan`. It'd make a loop. A graph. We want a tree, not a graph. No loops, otherwise the search algorithm would never stop. Anyways EPTG will prevent that. If you get smart and edit `eptg.json` by hand to make a loop, search will stop working and EPTG will freeze. Nice job.

# How it works
When you open a folder you haven't opened with EPTG before, it scans it and all subdirectories, and filters for known file extensions (e.g: .jpg, .jpeg, .png, .gif). As you tag those files, it creates a file named `eptg.json` in the folder you've opened.

When you open that folder again, it'll scan all the files again and load the tags from `eptg.json`.

If you're curious about how the "Find similar pictures" tool work, it's similar to [this answer](https://softwareengineering.stackexchange.com/a/92919/7588) on stackoverflow.