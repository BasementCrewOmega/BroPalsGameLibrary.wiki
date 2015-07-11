### GUI classes

GUIs are the buttons and text labels that overlay the game, usually the GUI is drawn last.

The core classes in the GUI package:
* `GuiElement` is the super class of all GUI elements; extend to make custom GUI elements.
* `GuiImage` draws a static image.
* `GuiButton` implements a simple GUI button that uses images as down, hover, and up states.
* `GuiText` implements a simple text box that can have a background image.
* `GuiButtonAction` is used in conjunction with GuiButton so that something can happen when it's clicked

Then some organizational classes:
* `GuiGroup` groups together multiple GUI elements into one easy to handle piece.
* `Gui` groups together multiple GuiGroups.

### Putting in GUIs

To put in GUIs in your game, just make a new instance of either `GuiImage`, `GuiButton`, `GuiText`, or anything that implements `GuiElement`, and call their `mouseInput()`, `update()`, and `render()` functions when you want them to be be shown.

    public class GuiState extends GameState implements GuiButtonAction {

        private GuiButton button;
    
        @Override
        public void update() {
            Point mousePosition = getWindow().getMousePosition();
            button.update(mousePosition.x, mousePosition.y);
        }

        @Override
        public void render(Object graphicsObj) {
            button.render(graphicsObj);
        }

        @Override
        public void onEnter() {
            button = new GuiButton(
                    50, //X position of the GuiButton (top left corner)
                    50, //Y position of the GuiButton
                    100, //Width of the GuiButton
                    30, //Height of the GuiButton
                    getImage("down"), //The "down" image 
                    getImage("up"), //The "up" image
                    getImage("hover"), //The "hover" image
                    this //The action to have ran when the button is pressed
            );
        }

        @Override
        public void onExit() {
        }

        @Override
        public void key(KeyEvent e, boolean pressed) {
        }
    
        @Override
        public void mouse(MouseEvent e, boolean pressed) {
            /* 
                Send mouse input to the GuiButton so that it may
                react on being pressed.
            */
            if (pressed) {
                button.mouseInput(e.getX(), e.getY());
            }
        }
    
        /* Called when the GuiButton is pressed */
        @Override
        public void onButtonPress() {
            InfoLogger.println("Pressed the button");
        }
    }

### Making things cleaner

What if you have 2 GuiElements? 5? 100? That is a lot of instance fields.

GuiElements can be grouped together by using GuiGroup, so that it can be treated almost as a single
GuiElement:

    group = new GuiGroup();
    group.addElement(new GuiText("Sample Text", 0, 0, 100, 40));
    group.addElement(new GuiImage(0, 0, 100, 40, getImage("image")));

What if you have multiple GuiGroups, and each one showed at different times depending on the state of the
game? Gui lets you add multiple GuiGroups to it, assigning a name. Then enable and disable them by using its assigned name.

    Gui gui = new Gui();
    gui.addGroup("group1", group1);
    gui.addGroup("group2", group2);
    gui.disable("group2");
    gui.enable("group1");
