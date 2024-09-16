Welcome, this is the compressor script i made that allows you to compress clips either one by one, or in bulk using Handbrake!

Check out Handbrake!
https://handbrake.fr/docs/

Why was this made?
I use Nvidia shadowplay to capture clips, but shadowplay cannot make the clips less than 15mbs so i couldn't show it to my friends because of the upload size restrictions. I used to capture the clips and compress them via Microsofts Clip Champ one by one, but that took waaay to long and it was complicated to work with multiple clips, so i came up with this script to make my life easier!

How to use?
Firstly, run the script called setup.bat, this script will move the handbrake folder to your C: drive, then it will add handbrake to your system environmental variables to the path section

after the setup is done, move the clips that you want to be compressed to the "high res" folder, after that start the compressor.bat file and select the first option. The first option will compress every clip located in the high res folder and move the compressed clips to the "compressed" folder. 

Note: if there are clips in the compressed folder, the script will ask you if you want to run dump.bat first, dump.bat will delete every compressed clip from the compressed folder!

Theres also a second option which compresses EVERY clip found in your Videos folder, this is your best choice if you plan to back up things to an external drive!

Note: Dont forget to change your path if shadowplay saves clips to a different folder! you can edit the path by right clicking the compressor script, click on edit and change the path on the top of the script!

if the setup script fails for whatever reason heres how to do add handbrake to the system variables:
right click on the start button > system > advanced system settings > environmental variables > under system variables, click on path > click on edit > click on new > type in C:\handbrake (or whatever your path and folder name is) > click ok

to check if it works, open cmd and type in HandBrakeCli, if it comes up with an answer, its done! now you can run the script!
for the folder, just move the handbrake folder to your C drive manually!


### Edit: Discord update
## Discord has reduced the upload limit to 8-10mbs, which sucks and it makes the script uselss since the compressed clips are around 10mbs or so, you could try lowering the capture settings but that will make the clips look even worse, F discord

The idea was made by Spooky, code has been written by ChatGpt, it took longer than it should have..