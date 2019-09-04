# Adding The Code

Okay now that you have your project set up we can get coding. In your project right click and "Create new Class" and name it, and the package to what ever you want, usually like a backwards URL `com.mycompany.myapp` what ever you want. I'm going to name mine "FlatPixelTest".

This is not a Java Tutorial so i'm not gonna explain Inheritance or class extensions if you need help with that, a Google search is gonna be your best friend.

Okay so your class needs to extend the `TemplateGame` class.

```java
public class FlatPixelTest extends TemplateGame{

}
```

Eclipse Should Start Complaining that it does not know what "Template Game" is, you just need to import the class.
**`Ctrl + Shift + O`** Should fix these issues. And next it will complain about missing methods, just hover over the class name, and click "Create constructor" and then "Add Unimplemented Methods"

```java
import org.newdawn.slick.GameContainer;
import org.newdawn.slick.SlickException;
import io.infinitestrike.core.TemplateGame;

public class FlatPixelTest extends TemplateGame{
    public FlatPixelTest(String name) {
        super(name);
    }

    @Override
    public void initStatesList(GameContainer arg0) throws SlickException {
		
    }
}
```

This is what you should have.

Next We need to create a game state. Create a new class and make it extend `LevelState` and just rinse and repeat the steps above. And then go back to the last document and add a few lines.

All levels should be indexed and referenced with numbers, and those numbers should be their ID.
So lets create a constant named `LEVEL_001`

```java
public static final int LEVEL_001 = 0x000001;
```

Now we need to Instantiate the level in the `initStatesList` function, and set its size to that of the Game.
You can do it like this.

```java
@Override
public void initStatesList(GameContainer arg0) throws SlickException {
    this.addState(new TestLevelState(LEVEL_001,arg0.getWidth(),arg0.getHeight()));
}
```

You can see that we use out constant as the level id, and since its static and public, it effectively makes it a global variable that you can use to change levels and reference objects in other levels if they are active.

Now this would not be a Tutorial without the hello world, so we need to make that happen, in your level state code
go to the `draw` method and insert these lines:

```java
arg2.setColor(new Color(
    new Random().nextInt(255),
    new Random().nextInt(255),
    new Random().nextInt(255)
));

arg2.drawString("Hello, World from FlatPixel",30,30);
```

Random will need to be imported.

Now you can go ahead and press the run button but you will not be able to find your class.
Because we have not made a main method or **__Entry Point__**

So go ahead and create a main method in your TemplateGame class.

This is mine:
```java
public static void main(String[] args) {
    try {
        AppGameContainer agc = new AppGameContainer(new FlatPixelTest("My Hello World Game."));
	agc.setDisplayMode(800, 600, false);
	agc.start();
    }catch(Exception e) {
	LogBot.logDataVerbose(e, Status.ERROR, e.getLocalizedMessage());
    }
}
```
This is my Main Method, as you can see we created the window, using `AppGameContainer` and within its constructor we instantiate our game class and give it a name. The `setDisplayMode` method helps us shape our window, i set mine to be 800 x 600 and for it to NOT be full screen, you can if you want.  The engine does not have the ESC key pre-configured to kill the application so you will have to do that yourself and its REALLY easy.

In the constructor of your `TemplateGame` class, add this snippet: 

```java
this.registerGlobalAction(new GlobalAction() {
    @Override
    public void performAction(TemplateGame game) {
        if(game.getContainer().getInput().isKeyDown(Input.KEY_ESCAPE)) {
	    FlatPixelTest.this.exit(0);
	}
    }
});
```

Now, when you tap the ESC key, the game will stop, even in Full Screen.

## This should be our finished project:
![Our Finished demo](https://i.imgur.com/5kP7Rzd.png)