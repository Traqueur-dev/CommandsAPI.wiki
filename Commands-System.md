# 📘 CommandsAPI – Command Registration & Usage Guide

This guide explains how to register and configure commands using CommandsAPI v4.

---

## ✅ Basic Command Registration

```java
import fr.traqueur.platform.spigot.command.Command;
import fr.traqueur.platform.spigot.command.CommandManager;

public class HelloCommand extends Command<MyPlugin> {

    public HelloCommand(MyPlugin plugin) {
        super(plugin, "hello");
    }

    @Override
    public void execute(CommandSender sender, Arguments args) {
        sender.sendMessage("Hello World!");
    }
}
```

Register the command in your plugin:

```java
public class MyPlugin extends JavaPlugin {

    private CommandManager<MyPlugin> commandManager;

    @Override
    public void onEnable() {
        commandManager = new CommandManager<>(this);
        commandManager.registerCommand(new HelloCommand(this));
    }
}
```

---

## 🧭 Platform-Specific `Command` and `CommandManager`

Each platform module (e.g., `platform-spigot`, `platform-velocity`, etc.) provides its own version of the `Command` and `CommandManager` classes, located in a platform-specific package.

These platform versions:
- Keep the class names `Command<T>` and `CommandManager<T>`
- Already define the correct sender type (`S`)
- Are located in the **same package**

### ✅ Why use them?

Using the platform-specific classes:
- Simplifies code (no need to specify sender type)
- Ensures type safety
- Provides platform-specific behavior automatically

### 📦 Example (Spigot)

```java
import fr.traqueur.platform.spigot.command.Command;
import fr.traqueur.platform.spigot.command.CommandManager;
```

This is equivalent to:

```java
Command<MyPlugin, CommandSender>
CommandManager<MyPlugin, CommandSender>
```

---

## 🔧 Command Configuration Methods

### `setUsage(String usage)`
Sets the usage string. If not set, a dynamic usage is generated.

```java
setUsage("/hello <name>");
```

---

### `setPermission(String permission)`
Defines the required permission to run the command.

```java
setPermission("plugin.hello.use");
```

---

### `addAlias(String... aliases)`
Adds alternative labels for the command.

```java
addAlias("hi", "hey");
```

---

### `setGameOnly(boolean gameOnly)`
Restricts the command to in-game players.

```java
setGameOnly(true);
```

---

### `setDescription(String description)`
Sets a help description for the command.

```java
setDescription("Sends a greeting.");
```

---

## 📂 Subcommands

### 🔁 Classic Subcommand Setup

```java
public class SubCommand extends Command<MyPlugin> {
    public SubCommand(MyPlugin plugin) {
        super(plugin, "sub");
    }

    @Override
    public void execute(CommandSender sender, Arguments args) {
        sender.sendMessage("Subcommand executed!");
    }
}

public class HelloCommand extends Command<MyPlugin> {
    public HelloCommand(MyPlugin plugin) {
        super(plugin, "hello");
        addSubcommand(new SubCommand(plugin));
    }

    @Override
    public void execute(CommandSender sender, Arguments args) {
        sender.sendMessage("Main command executed.");
    }
}
```

---

### ☑️ Dotted Notation (`hello.sub`)

```java
public class SubWithDotCommand extends Command<MyPlugin> {

    public SubWithDotCommand(MyPlugin plugin) {
        super(plugin, "hello.sub");
        setDescription("A subcommand");
        setUsage("/hello sub");
    }

    @Override
    public void execute(CommandSender sender, Arguments args) {
        sender.sendMessage("This is a subcommand!");
    }
}
```

Then register it:

```java
commandManager.registerCommand(new SubWithDotCommand(this));
```

---

## 🛡 Permission & Alias Behavior in Subcommands

- Subcommands enforce their own permission.
- If the main command has aliases, subcommands inherit those:

```bash
/myalias sub
```

---

## 🗑️ Unregistering Commands

You can unregister by name or command instance:

### From `CommandManager`:

```java
commandManager.unregisterCommand("hello");
commandManager.unregisterCommand("hello", true); // includes subcommands
```

### From the `Command` instance:

```java
helloCommand.unregister();
helloCommand.unregister(true);
```

✅ Removes all aliases  
✅ Supports full unregistration

---

## 🔄 Registering Multiple Commands

```java
commandManager.registerCommand(new HelloCommand(this));
commandManager.registerCommand(new SubWithDotCommand(this));
```

Use `registerCommand` for each command individually.

---

## 🧠 Advanced: Generic Core Classes

If you're building a new adapter or working cross-platform, you may use the generic classes from the core:

```java
import fr.traqueur.commandsapi.core.command.Command;
import fr.traqueur.commandsapi.core.manager.CommandManager;

CommandManager<MyPlugin, CommandSender> manager = new CommandManager<>(...);
```

Otherwise, prefer platform-specific classes for simplicity.

---

Happy coding with CommandsAPI!