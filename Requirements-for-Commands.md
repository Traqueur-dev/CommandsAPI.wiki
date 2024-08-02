## Documentation: Conditional Command Requirements

### Overview

The `Requirement` interface provides a way to define conditions that must be met for a command to execute. These conditions are checked externally from the command execution environment. This feature allows for more dynamic and context-sensitive commands, enhancing gameplay control and flexibility.

### Class and Interface Definitions

#### `Requirement` Interface

```java
package fr.traqueur.commands.api.requirements;

import fr.traqueur.commands.api.requirements.impl.WorldRequirement;
import org.bukkit.Bukkit;
import org.bukkit.command.CommandSender;

/**
 * The interface Requirement.
 * <p>
 *     This interface is used to represent a requirement for commandsender externally of command execution environment.
 * </p>
 */
public interface Requirement {

    /**
     * The overworld requirement.
     */
    Requirement OVERWORLD_REQUIREMENT = new WorldRequirement(Bukkit.getWorld("world"));

    /**
     * The nether requirement.
     */
    Requirement NETHER_REQUIREMENT = new WorldRequirement(Bukkit.getWorld("world_nether"));

    /**
     * The end requirement.
     */
    Requirement END_REQUIREMENT = new WorldRequirement(Bukkit.getWorld("world_the_end"));

    /**
     * Check if the sender meets the requirement.
     * @param sender The sender
     * @return true if the sender meets the requirement, false otherwise
     */
    boolean check(CommandSender sender);

    /**
     * Get the error message if the sender doesn't meet the requirement.
     * @return The error message
     */
    String errorMessage();
}
```

### Conditional Requirements

The `Requirement` interface defines conditions that must be met by the `CommandSender` for the command to execute. If the conditions are not met, the command will not execute, and an error message will be displayed to the sender.

#### Predefined Requirements

- **Overworld Requirement**:
  - `Requirement OVERWORLD_REQUIREMENT`
  - Checks if the sender is in the Overworld (`world`).
- **Nether Requirement**:
  - `Requirement NETHER_REQUIREMENT`
  - Checks if the sender is in the Nether (`world_nether`).
- **End Requirement**:
  - `Requirement END_REQUIREMENT`
  - Checks if the sender is in the End (`world_the_end`).
- **Zone Requirement**
  - ZoneRequirement Class
  - Check if the sender is in a specific zone

### Adding Requirements to Commands

To add requirements to a command, use the `addRequirements(Requirement... requirements)` method in the `Command` class. This method allows you to specify multiple requirements that must be satisfied for the command to execute.

#### `Command` Class: `addRequirements` Method

```java
public class Command {

    // Other methods and fields

    /**
     * Add requirements to the command.
     * @param requirements The requirements to be added
     */
    public void addRequirements(Requirement... requirements) {
        // Implementation to add requirements to the command
    }
}
```

### Example Usage

Here is an example of how to use the `Requirement` interface and the `addRequirements` method to create a command that only executes if the player is in the Overworld:

```java
public class ExampleCommand extends Command {

    public ExampleCommand() {
        // Adding the Overworld requirement to the command
        addRequirements(Requirement.OVERWORLD_REQUIREMENT);
    }

    @Override
    public void execute(CommandSender sender, Arguments args) {        
        sender.sendMessage("Command executed successfully!");
    }
}
```

In this example, the `ExampleCommand` will only execute if the sender is in the Overworld. If the sender is in any other world, the command will not execute, and the sender will receive an appropriate error message.

### Error Handling

When a `CommandSender` does not meet the specified requirements, the `errorMessage` method of the `Requirement` interface will provide a suitable error message to inform the sender why the command could not be executed. If `errorMessage` is empty an generic message from MessageHandler is send.

### Conclusion

The `Requirement` interface and the `addRequirements` method provide a robust framework for adding conditional checks to commands. By leveraging these features, you can create more dynamic and context-sensitive commands, improving overall gameplay experience and control.