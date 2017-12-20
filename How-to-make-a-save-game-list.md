In this guide, you will learn how to make your own SaveNet2 game save list for use in backing up your save games from your Android device using SaveNet2, the save game manager for Android.

No knowledge is needed, although some kind of JSON knowledge would be highly recommended.

## Step 1 - Forking this repository
![](https://i.imgur.com/unxCMMp.png)
First, fork this GitHub repository by pressing the fork button as shown above.

## Step 2 - Editing SaveDict.json

SaveNet2 save game lists have two main files. SaveDict.json and SaveNet2AppIcons.zip.

SaveDict.json is what we will be editing in this step. First, let's go over how to enter a game into the file

```json
{
   "game0": {
        "name": "Hovercraft: Takedown",
        "imagefile": "hc.png",
        "savedir": "/data/data/com.highscorehero.takedown/shared_prefs",
        "packagename": "com.highscorehero.takedown",
        "dumpsavepath": "/data/data/com.highscorehero.takedown/files/",
        "savedirname": "files"
    },
}
```
This is an example save game entry into SaveDict.json, for Hovercraft: Takedown.
Let's go over this line by line:

```{``` The beginning of the game list.

```"game0": {``` : This is the title of the game object. It can be anything, but in this case it is the word game with the game number.

```"name": "Hovercraft: Takedown",``` : This is the name of the game to display to the user that has the game in SaveNet2.

```"imagefile": "hc.png",``` : This is the name of the game image file in SaveNet2AppIcons.zip that SaveNet2 will display alongside with the game name (we'll add the image later, for now, just come up with a nice short image file name).

```"savedir": "/data/data/com.highscorehero.takedown/shared_prefs",``` : This is the absolute path to where this game keeps save games. This varies depending on game, but is usually either in /data/data/(packagename)/shared_prefs, /data/data/(packagename)/files, or somewhere in /sdcard/Android/data/(packagename). Your mileage may vary in finding it though.

```"packagename": "com.highscorehero.takedown",``` : The android package name of the game. This is used for game detection on whether a game exists on a device. This can easily be found through going to the game's Play Store page and finding the package in the link, as shown below.
![](https://i.imgur.com/24IOX6W.jpg)

```"dumpsavepath": "/data/data/com.highscorehero.takedown/files/",```: This is the directory of where to to copy the save to during when saves are being restored.

```"savedirname": "files"```: This is the name of the directory where the saves should be dumped.

```},``` The ending of the game object. In order for your JSON syntax to be valid, whenever there is another game object you MUST put the comma. Otherwise, you MUST omit the comma.

```}``` The end of the game list.

And there we go! That's the syntax to make a game list! All you need to do is change those values to suit your game and then you are done with editing SaveDict.json!

## Step 3 - Adding the game icon to SaveNet2AppIcons.zip

Now remember that ```"imagefile": "hc.png",```  code in SaveDict.json? This is where it gets important. You have to get the game icon file into the SaveNet2AppIcons.zip file.

Make sure the app icon is a good enough size that it will be seen on most devices (64x64 or 128x128 pixels should be good).

In order to do this, first download the base SaveNet2AppIcons.zip file [here](https://github.com/InsightGit/SaveNet2SaveGameList/raw/master/SaveNet2AppIcons.zip).

After which, using your OS's unzipper/zipper tool, add your image file with the EXACT name specified in the ```"imagefile": "hc.png",```-like code in the root of the archive, not inside ANY directories.

And presto, you are now done with the two files!

## Step 4 - Enabling GitHub Pages
![](https://i.imgur.com/JXSdeor.png)

On the top bar of your now forked complete repository, click on Settings, as shown above.

![](https://i.imgur.com/rnfj2OU.png)

Now, scroll down to the GitHub Pages section of Settings. When you are there, under Source, click master branch and then click save, as shown above.

Congrats! You now have enabled GitHub's web publishing feature and now can test your game save list with SaveNet2!

## Step 5 - Testing archive with SaveNet2

![](https://i.imgur.com/xTo63AP.png)

On your device, open SaveNet2 and go to Settings. Once you get to settings, ensure that Disable downloading existing assets on start (may miss asset updates) is unchecked, and put in the text field next to Download link to repo (your GitHub username).github.io/SaveNet2SaveGameList.(without the period), as shown above. 

Then put those changes to effect by pressing the back button and restarting SaveNet2. If you did everything right, you should see that SaveNet2 loaded without error. If you messed up a step, you might see something like below:

![](https://i.imgur.com/g1e1X4d.png)


In that case, go back to Settings, set Download link to repo back to the default (infernostudios.me), and go back and see what you did wrong.