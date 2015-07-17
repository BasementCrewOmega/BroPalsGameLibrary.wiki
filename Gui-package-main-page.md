This page describes the gui package and how to use it.

### Classes
* GuiElement - The superclass for all individual pieces of the Gui. It defines a rectangular area of the screen that the element occupies and handles enabled / disabled state. You can extend this to create your own GuiElements.
* GuiImage - Simple Gui element for displaying an image.
* GuiButton - Simple Gui element for creating a click-button by providing it some images and an action listener.
* GuiButtonAction - Interface for making something happen when a GuiButton is clicked.
* GuiProgressBar - Makes simple, solid color progress bars.
* GuiText - Simple Gui element that behaves like a text box with word wrapping functionality.
* GuiGroup - Groups together multiple GuiElement objects. Good for handling different "screens" or "layers" of Gui elements.
* Gui - Manages multiple GuiGroups.

### Using GuiElements

Gui elements are added to the game when you call their `update`, `render`, and `mouseInput `functions in the appropriate loops:

    public class TestClass extends GameState {

        private GuiButton guiButton;

        @Override
        public void update(int mills) {
            //Get the mouse position
            Point mousePosition = getWindow().getMousePosition();
            //If the mouse is not in the window, then
            //getMousePosition returns null.
            if (mousePosition != null) {
                guiButton.update(mousePosition.x, mousePosition.y);
            }
        }

        @Override
        public void render(Object graphicsObj) {        
            guiButton.render(graphicsObj);
        }

        @Override
        public void onEnter() {
            guiButton = new GuiButton(
                    50, //Top left X
                    50, //Top left Y
                    100, //Width in pixels
                    100, //Height in pixels
                    //Down state image. This is when the button
                    //has been pressed
                    getImage("buttonDown.png"),
                    //Up state image. This is when the button
                    //is not having the mouse hover over it.
                    getImage("buttonUp.png"), 
                    //Hover state image. This is when the mouse
                    //is hovering over the button, but not
                    //pressing it.
                    getImage("buttonHover.png"),
                    //The action that happens when
                    //the button is pressed.
                    new CoolGuiButtonAction()
            );
        }

        @Override
        public void onExit() {
        }

        @Override
        public void mouse(int mousebutton, int x, int y, boolean pressed) {
            if (pressed) {
                guiButton.mouseInput(x, y);
            }
        }

        class CoolGuiButtonAction implements GuiButtonAction {

            @Override
            public void onButtonPress() {
                InfoLogger.println("Pressed the button");
            }

        }
    }