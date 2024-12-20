
# CommandLib Wiki

CommandLib is a lightweight command handling library for Bukkit/Spigot plugins. It simplifies the process of creating and managing commands and subcommands, allowing developers to focus on their plugin's functionality.

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Getting Started](#getting-started)
  - [Creating Subcommands](#creating-subcommands)
  - [Initialization](#initialization)
  - [Creating Commands](#creating-commands)
  - [Registering Commands](#registering-commands)
- [Usage Example](#usage-example)
- [SubCommand Interface](#subcommand-interface)
- [Contributing](#contributing)
- [License](#license)

## Features

- Easy command and subcommand registration
- Automatic tab completion support
- Clear usage messages for commands
- Flexible structure for command handling

## Installation

1. Download the latest version of CommandLib from the releases section.
2. Add the CommandLib JAR file to your plugin's `libs` folder or include it as a dependency in your build system (e.g., Maven, Gradle).

## Getting Started

### Creating Subcommands

To create a subcommand, implement the `SubCommand` interface. This interface requires you to define the `executeCommand` and `onTabComplete` methods. Here’s an example:

```java
public class MySubCommand implements SubCommand {
    @Override
    public boolean executeCommand(CommandSender sender, Command cmd, String label, String[] args) {
        sender.sendMessage("MySubCommand executed!");
        return true;
    }

    @Override
    public List<String> onTabComplete(CommandSender sender, Command cmd, String label, String[] args) {
        // Return a list of suggestions for tab completion
        return List.of("option1", "option2");
    }

    @Override
    public String getDescription() {
        return "Executes MySubCommand";
    }
}
```
### Initialization

To use CommandLib, you need to initialize it in your main plugin class. Call the  `initialize`  method in your  `onEnable`  method:
```java
@Override
public void onEnable() {
    CommandLib.initialize(this);
}
```
### Creating Commands

To create a command, extend the  `BaseCommand`  class and register your subcommands in the constructor:

```java
public class MyCommand extends BaseCommand {
    public MyCommand() {
        super("mycommand");
        registerSubCommand("sub1", new MySubCommand());
        // Register more subcommands as needed
    }
}
```

## Usage Example

Here’s a complete example of how to use CommandLib in your plugin:

```java
public class YourPlugin extends JavaPlugin {  
    @Override  
    public void onEnable() {  
        // Initialize CommandLib with this plugin instance  
        CommandLib.initialize(this);  
  
        // Register your commands  
        CommandLib.registerCommand(new MyCommand());  
    }  
}
```
## SubCommand Interface

The  `SubCommand`  interface is used to define subcommands. It requires the following methods:
-   `boolean executeCommand(CommandSender sender, Command cmd, String label, String[] args)`: Executes the subcommand logic.
-   `List<String> onTabComplete(CommandSender sender, Command cmd, String label, String[] args)`: Provides tab completion suggestions.
-   `String getDescription()`: Returns a description of the subcommand.

## Contributing

Contributions are welcome! If you have suggestions or improvements, feel free to open an issue or submit a pull request.

## License

This project is licensed under the MIT License. See the [LICENSE](https://github.com/Mardssss/CommandLib/blob/master/LICENSE) file for details.