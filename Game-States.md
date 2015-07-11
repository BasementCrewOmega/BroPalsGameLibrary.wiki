A GameState is a class we use to put all of the updating, rendering, and input handling in one class so that everything can have easier access to each other while still being organized. Ideally, every GameState is a different kind of screen in the game (main menu, game, options, etc.).

### Making a GameState
To create a new GameState, simply make a new class that extends GameState, implementing the `update`, `render`, `onEnter`, and `onExit` methods.

    public class PongGameState extends GameState {
        
        @Override
        public void update() { /*update code*/ }

        @Override
        public void render(Object graphicsObj) { /*render code*/ }

        @Override
        public void onEnter() { /*code that runs when you first set 
                                  this as the active state*/ }

        @Override
        public void onExit() { /*code that runs when this state
                                 is being removed from being the
                                 active state*/ }
    }

The `render` method takes a generic `Object` as the graphics object so it can support different kinds of graphics objects in case we don't use Java's graphics.

In addition to these methods, all of the methods from `java.awt.event.KeyListener` and `java.awt.event.MouseListener` should also be inserted.

### Running it with GameStateRunner
Now that you have a GameState, you  can actually start the update and render loop so your game can do stuff. First, we need to create a GameStateRunner object, which takes a GameWindow as a parameter.

    GameStateRunner runner = new GameStateRunner(new GameWindow("My Game", 800, 600));

Now you can create and set your game state object as the active state and start looping. When a GameState becomes the active state, it also listens for all input events from GameWindow's internal `Canvas` object.

    runner.setState(new PongGameState());
    runner.loop();

Calling `loop` will continuously update and render the active game state until you close the window or set a different game state as the active state.

### Accessing stuff from GameState
You can access a lot of important objects easily from GameState. By calling `getWindow()`, `getAssetBank()`, or `getGameStateRunner()`, you can access the window that is being used for rendering, the AssetBank from the GameStateRunner class running the GameState, or the GameStateRunner running this state, respectively.
