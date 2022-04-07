## In this tutorial, I will explain how to create a project with gamemkr-java
*Note: tutorials marked with "outdated" means that the tutorial has not been updated to match the latest version of the engine. Use outdated tutorials at your own risk.*
### Step 1:
First things first, you'll need to download the jar file that contains the engine. It can be found [here](https://github.com/jcurtis06/gamemkr-java/releases). Make sure you download the latest version.

### Step 2:
Next, we need to create an empty Java project. This differs depending on your IDE. Add the jar file as an external library 
<br>*(In IntelliJ, go to File > Project Structure > Libraries, click the plus, then select "Add External Jars" and locate `gamemkr-java.jar`)*

### Step 3:
Create a package in your `src` directory. Create a new class and name it Main. Add the following:
```java
public static void main(String[] args) {

}
```
*quick tip: if you're using IntelliJ, simply type "main", then press enter*

### Step 4:
Now we need to make an instance of the engine. To do so, make a new instance in your main class, *outside* of the main method
```java
public static JavaEngine javaEngine = new JavaEngine();
```

### Step 5:
Next, let's initialize the engine *within* the main method
```java
javaEngine.initialize();
```

### Step 6:
Let's create our window. To do so, add the following lines *inside* your main method
```java
Window window = new Window("My Game", false, 500, 500);
SwingUtilities.invokeLater(() -> javaEngine.initializeWindow(window));
```

### Step 7:
Run the main method. If a window appears, then you have successfully set up your project!

### Final code:
Main.java:
```java
public class Main {
    public static JavaEngine javaEngine = new JavaEngine();
    public static void main(String[] args) {
        javaEngine.initialize();

        Window window = new Window("Game", false, 500, 500);
        SwingUtilities.invokeLater(() -> javaEngine.initializeWindow(window));
    }
}
```
