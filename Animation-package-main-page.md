This page describes the animation package and how to use it.

### Classes

* Animation - Contains a list of Track objects and keeps track of one that is its "current" track.
* Track - Contains a static list of BufferedImage objects that are its frames.

You can think of an Animation almost as a CD player for Track objects. It can only "play" one track at a time, and if you want to, you can stop the player, and put a new CD in.

### Setting up track objects

There are currently two methods to create Track objects:

1. Directly give the frame information
2. Give an image that should be chunked into multiple rows and columns

Method 1 is as simple as

    BufferedImage[] imageData;
    ... image loading code here
    Track track = new Track(imageData);

For Method 2, you need to provide the Track with a single image, and then tell the Track how to cut up
that image up by giving it the size of each frame. Frames will be cut out left to right, top to bottom, similar to how one reads English:

    BufferedImage spriteSheet;
    ... image loading code here
    Track track = new Track(spriteSheet, frameWidth, frameHeight);

### Animation object Usage

Usage of the Animation object itself is rather simple: just create an Animation object, and add the Track objects to it; addTrack returns the index of the track that was just added, so you can store that number for later if you need to.

    Animation animation = new Animation();
    int walkingRightIndex = animation.addTrack(walkingRight);
    int walkingLeftIndex = animation.addTrack(walkingLeft);

Once your tracks have been added, you just need to call

    animation.update();

Every frame to have the animation run through the frames of animation of the current track. Use

     BufferedImage currentFrameofAnimation = animation.getCurrentImage();

to get the current frame in order to render it. Finally, if you need to change the currently updated track, then use

    animation.setTrack(trackIndex);