This page describes the IO package and how to use its members.

### BinaryFileStorage

BinaryFileStorage is an object designed to read and write objects that are contained in a binary file. It needs to be extended to be useful. An example that reads and writes rectangles.

    import java.awt.Rectangle;
    
    public class BinaryFileStorageImplementation extends BinaryFileStorage<Rectangle> {
    
    @Override
    public Rectangle readFile(File file) {
        openInput(file); //Need to open the input stream
        Rectangle rect = new Rectangle(
            readInt(), //Each call to readInt() advances the stream by 4 bytes
            readInt(),
            readInt(),
            readInt()
        );
        closeInput(); //Need to close the input stream
    }
    
    @Override
    public void writeFile(Rectangle rect, File file) {
        openOutput(file); //Need to open the output stream too
        //Need to write it in the same order that you read it
        writeInt(rect.x);
        writeInt(rect.y);
        writeInt(rect.width);
        writeInt(rect.height);
        closeOutput(); //Need to close the output stream
    }

Overriding `readFile` and `writeFile` is required for BinaryFileStorage to work. `openInput` opens the internal DataInputStream, while `closeInput` closes the internal DataInputStream. `openOutput` / `closeOutput` opens and closes the internal DataOutputStream respectively.

BinaryFileStorage supports read / write functions for `byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`, and `String`.

### PropertiesReader

PropertiesReader is a fixed-functionality class that is for reading property-value paired property files. Only the `boolean`, `int`, `float`, and `String` types work for this class.

All properties files read by this class are expected to have this format:

    <property-name>=<value> //New line
    <property-name>=<value>
    ...

so if you had a file that contained the following text

    root=my/root/file
    fullscreen=false
    scale_factor=2.34
    width=400
    height=300

and if it was in a file called `properties.txt` in the same directory that your Java program is running, then the code to read it would be:

    PropertiesReader pr = new PropertiesReader();
    pr.readProperties("properties.txt");

You could then get the values of each property by passing the property name (the left side of the equals sign) by doing:

    String root = pr.getProperty("root");
    boolean fc = pr.getProperty("fullscreen");
    float scaleFactor = pr.getProperty("scale_factor");
    int width = pr.getProperty("width");
    int height = pr.getProperty("height");

Subsequent calls to `readProperties` replaces the property-value data inside the PropertiesReader with new property-value data. If you have two different property files, and you need the properties for each at the same time, then that would require two different PropertiesReader objects.


### AssetLoader and AssetManager

* AssetLoaders are containers that hold the code for how an asset is loaded, and they act as asset cacheds
* AssetManager holds these AssetLoaders and provides methods to interact with them

AssetManager objects needs to be supplied with the root directory: all assets will be searched relative to that root. If you don't give it a root, it just uses the default directory.

    AssetManager assetLoader = new AssetManager(new File("assets_folder"));

GameStateRunner comes prebuilt with an AssetManager that uses its empty constructor, which will make the asset root the default directory, but you can still set the AssetManager that it uses.

To load assets, use the different load*() functions or, the generic loadAsset() function.

    assetManager.loadImage(
        "images/image.png", //The location of the asset relative to the AssetLoader's root directory
        "image"
    );
    assetManager.loadSoundEffect("sounds/sound.wav", "sound");

and one can get the loaded assets from the AssetManager by giving it its assigned key

    BufferedImage image = assetManager.getImage("image");
    SoundEffect soundEffect = assetManager.getSoundEffect("sound");
