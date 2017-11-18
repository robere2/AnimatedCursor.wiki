While making your own crosshair is more advanced, it isn't too hard!
What you'll need:

* Image editing software (I recommend Paint.NET)
* A text editor

## Step One

Understand the animation system. All animations are stored in a `.png` image file, each frame being 1/16th by 1/16th of the image's size. If you want your crosshair to be 32x32 pixels, then you'd need to create a new image canvas that is 512x512 (512 / 32 = 16). White backgrounds are rendered, so make sure to make the background transparent by deleting all that white space that you don't want visible!

When it comes time to render a crosshair in a PNG file, the frames are picked in an up-to-down, left-to-right basis. For example, here's a sample grid to demonstrate the size of each frame and where they are in order:

![Sample frame layout](https://i.imgur.com/VaZLuAf.png)

The mod will loop through each box at the framerate set in the config until the box that it's currently on is beyond the number of total frames in the animation (also set in the config), at which point it loops back to the beginning.

## Step Two

Create a new canvas in the side that you'd like and add in each crosshair frame for the animation. If you only want one frame (i.e. no animation), then you only need to fill in the top-left corner. Continue putting each frame into its appropriate section of pixels until you're done.

## Step Three

All animations should be stored in `.minecraft/crosshair/assets/animatedcrosshair/` (`.minecraft` being wherever your Minecraft folder is). Save your new image file as a `.png` to that folder. The file should be named whatever you want it to be called in the game (although the name must be all **lowercase**!)

## Step Four

Create a new .properties file with the same name as your image in the same folder. For example, if your image file is titled "crosshair.png", then your properties file should be "crosshair.properties". Open the file with a text editor and paste the following code into it, and save:

`{
  "frame": 0,
  "frameCount": 1,
  "frameRate": 0,
  "negativeColor": true,
  "crosshairScale": 1,
  "colorModifier": {
    "value": -1,
    "falpha": 0
  },
  "chromaColor": false
}`

This file contains all the settings corresponding to your crosshair. It might be easiest to edit this file from in-game, to make sure you don't make any mistakes, so we can just close it now.

## Step Five

Start the game, do `/crosshair`, and navigate until you find your crosshair. Hopefully it will show up! If it doesn't, then you've done something wrong. Feel free to ask for help! You should be able to now click on "Configure" to change all the settings for your crosshair. Once you're done, click "Save" and voila! You've just made yourself a crosshair!