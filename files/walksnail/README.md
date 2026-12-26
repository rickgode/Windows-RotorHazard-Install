If this helps anyone else, here is what I did after I ssh'd into my pi rotorhazard.  I wanted to add these extra frequencies that Walksnail uses:

		R9: 5620,
		R10: 5580,
		R11: 5540,
		R12: 5500,
		R13: 5460,
		R14: 5420,
		R15: 5380,

Before making any changes, any currently-running RotorHazard server should be stopped.  If installed as a service, it may be stopped with a command like:
```
sudo systemctl stop rotorhazard
```
Start at the Home Directory
```
cd
```
Change Directories
```
cd RotorHazard/src/server/static
```
I renamed the rotorhazard.js by adding .old just in case I need to go back.
```
mv rotorhazard.js rotorhazard.js.old
```
Now I'll download the new rotorhazard.js from github change the folder to 4.2 or 4.3 for an older version (current version 4.5)
```
wget  https://raw.githubusercontent.com/rickgode/Windows-RotorHazard-Install/main/files/walksnail/4.5/rotorhazard.js
```
And while you are in there you might as well update
```
sudo apt update && sudo apt upgrade
```
<h2>For RotorHazard 4.6 beta1</h2>

You'll need to stop RotorHazard.  It may be stopped with a command like:
```
sudo systemctl stop rotorhazard
```
Change Directories
```
cd ~/RotorHazard/src/server
```
I renamed the frequencies.py by adding .old just in case I need to go back.
```
mv frequencies.py frequencies.py.old
```
Now I'll download the new frequencies.py from github change the folder to 4.2 or 4.3 for an older version (current beta version 4.6)
```
wget  https://raw.githubusercontent.com/rickgode/Windows-RotorHazard-Install/main/files/walksnail/4.6/frequencies.py
```
And while you are in there you might as well update
```
sudo apt update && sudo apt upgrade
```
