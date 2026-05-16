The script is intended to be a set and forget solution that shouldn't need to be accessed often after being setup. However some may find it convenient to have a Steam shortcut to make it easy to access the script from Steam Game Mode/Big Picture.

### To add all-ways-egpu to Steam:

1. In Steam desktop go to Games>"Add a Non-Steam Game to My Library..." and choose All-Ways-eGPU

2. Right click on All-Ways-eGPU in your steam library and click Properties...

3. Change the Target to a terminal program like "konsole" (many others will work as well so choose whatever favorite you have installed)

4. Change the Launch Options to: LD_PRELOAD="" %command% -e "all-ways-egpu"

The final shortcut looks like this:
<img width="1920" height="1080" alt="All-Ways-eGPU Steam" src="https://github.com/user-attachments/assets/ec7b33d5-785d-49d7-a017-85380145ba55"/>
You should now be able to use this shortcut to launch the script from Steam Game Mode