Welcome, this is the compressor script i made.

Why was this made?
I use Nvidia shadowplay to capture clips, but shadowplay cannot make the clips less than 15mbs so i couldn't show it to my friends because of the upload size restrictions. I used to capture the clips and compress them via Microsofts Clip Champ one by one, but that took waaay to long and it was complicated to work with multiple clips, so i came up with this script to make my life easier!

How to use?
the first option only compresses the files in the "high res" folder, drag the files that you want to be compressed in this folder, start the script and it will compress them and save the compressed files in the "compressed" folder, the original high res clips will be deleted

the second option compresses and saves every clip within the "Videos" folder to the "compressed" folder

Note: for now i only tested it in the "Videos" folder, if you want to change the folder, edit the path in the batch script!

Note 2: You need HandBrake Cli for this to work, i included it in the folder as a rar file, but you will have to add it to the environment variables

heres how to do it:
right click on the start button > system > advanced system settings > environmental variables > under system variables, click on path > click on edit > click on new > type in C:\handbrake (or whatever your path and folder name is) > click ok

to check if it works, open cmd and type in HandBrakeCli, if it comes up with an answer, its done! now you can run the script!

The idea was made by Spooky, code has been written by ChatGpt, it took longer than it should have..