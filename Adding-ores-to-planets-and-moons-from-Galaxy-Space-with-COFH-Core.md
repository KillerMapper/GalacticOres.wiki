# How to add ores using COFHCore

Before anything, close your game and shut down the server if you're using one.

First thing to do is to go in the config folder of your MC instance, and look for the Galactictaft folder. Open the file "core.conf" with any text editor like Notepad++, Sublime Text, or just Notepad. Look for the line *"B:"Whitelist CoFHCore worldgen to generate its ores and lakes on planets"=false"* and replace "false" by "true". This will enable COFHCore generation on Galacticraft / Galaxy Space dimensions, which is blocked by default.

Then go back to the config folder, and open the cofh/world one. Create a new .json file (simply create a new file under a text editor and save it under .json format) and give it the name you want (only use letters, numbers, - and _; **no spaces!**). 

**WITH GALAXY SPACE 1.0.9 AND NEWER:**
Paste this in the file: http://pastebin.com/qqFNVmYr

**WITH GALAXY SPACE 1.0.8 AND LOWER:**
Paste this in the file: http://pastebin.com/ECW5i1hT

Save everything, start the game / server and ores should be generated on Galaxy Space dimensions.  
If you want to customize the generation, you can modify those values:

* clusterSize: the number of blocks the vein wil contain
* numCluster: the probability of a vein being generated in a chunk
* minHeight: minimal height to generate ores
* maxHeight: maximum height to generate ores

Feel free to modify other parameters, look at this page for explanations :http://teamcofh.com/docs/cofh-core/features/custom-world-generation/

# If it doesn't work

- Check the dimension IDs used by Galaxy Space, especially if you had to change them because ofan ID conflict, and modify the dimension IDs in the config file of COFH world folder to match them.
- Try /cofh reloadworldgen and see if COFH loaded it correctly. If it didn't, then check if the file is having a valid JSON content, or try to re-paste the pastebin in it
- You may be in an area of the map already generated. You can enable a retrogen if you want to get ores in already generated chunks (see the COFH wiki) or just go away in the map to generate new chunks with the ores in them.