### Instantiate the CommandManager

In your plugin's `onEnable` method, create a new instance of the `CommandManager` class and register your commands.

```java
public class MyPlugin extends JavaPlugin {

    private final CommandManager commandManager;

    @Override
    public void onEnable() {
        commandManager = new CommandManager(this);
    }
}
```

### Creating a Command

This is an exemple to create the simple commande `/hello`

```java
public class HelloCommand extends SimpleCommand {

    public HelloCommand(JavaPlugin plugin) {
        super(plugin, "hello");
    }

    @Override
    public void execute(CommandSender sender, Arguments args) {
        sender.sendMessage("Hello, world!");
    }
}
```

### Register a Command

```java
public class MyPlugin extends JavaPlugin {

    private final CommandManager commandManager;

    @Override
    public void onEnable() {
        commandManager = new CommandManager(this);
        commandManager.registerCommands(new HelloCommand(this));
    }
}
```
