Commands are a vital part of any plugin and there are probably over thousands of libraries that try to achieve the same exact thing I'm doing, providing a way to register commands easily.

My way is through annotated methods in any classes that implement `CommandRegistrable`.

## Getting started

You need to make a class file that has to implement `CommandRegistrable`. This interface inherently has no abstract methods for you to implement, it's just a way to mark that class as something that should have command methods for the registry to load.

```java
public class CommandClass implements CommandRegistrable {
    // Code here.
}
```

### Command Methods

Methods that qualify as command methods, those that will run when the player executes a command must:
- Have exactly 2 parameters.
- Accepts a CommandSource instance and a CommandArgument instance as parameters.
- Have `void` as return type.
- Be annotated with @Command.

Should but not required:
- The method should be public if possible, private methods will be a bit slower than public ones as the registry will fall back on reflections to invoke your method.
- The method should be an instance method if possible, static will still do fine though.

```java
@Command(value = "heal", senders = {SenderType.PLAYER}) // senders take an array of SenderType allowed to use the command.
@CommandPermission("command.heal") // if a sender does not have any permissions specified, the command will fail.
public void healCommand(CommandSource sender, CommandArgument args) {
    // Null-safe way using provided Property<Player>.
    sender.getPlayer().ifPresent(player -> player.setHealth(player.getMaxHealth()));

    // Can also invoke #orNull() or #get() to get a Player instance.
    Player player = sender.getPlayer().orNull();
    if(player != null) player.setHealth(player.getMaxHealth());
}
```

### Tab Methods

Tab methods that provide a list of completions, also have the similar requirements to command methods, except:
- The return type must be `List`, and should be `List<String>`
- The annotation must be @TabExecute

```java
// Only one thing to note, the autoFilter flag, if it is set to true, the list of suggested completions will
// be filtered according to the last argument currently being typed.
// So if you return {"Notch", "Jeb", "Dinnerbone"}, and the player is typing "not", only {"Notch"} will be returned.
// This flag is by default set to true, it is just here to demonstrate.
@TabExecute(value = "test", senders = {SenderType.PLAYER}, autoFilter = true) // same thing!
@CommandPermission("command.test") // same thing!
public List<String> testTab(CommandSource sender, CommandArgument args) {
    return Arrays.asList("Notch", "Jeb", "Dinnerbone");
}
```

### Loading

All command registrables must be registered through a provided registry. This registry will also warn you if any of the methods is not to standards, but will ignore any method violating the return type or parameter types.

```java
CommandRegistry.register(plugin, CommandRegistrable);
```

If you want to use private methods as command/tab methods, please put the registration process inside that class, only so the registry can see those methods to optimize the invocations.

```java
public class CommandClass implements CommandRegistrable {
    public CommandClass(JavaPlugin plugin) {
        CommandRegistry.register(MethodHandles.lookup(), plugin, this);
    }

    @Command(...)
    private void privateCommandMethod(CommandSource sender, CommandArgument args) {
        // Implementation
    }
}
```

## Legacy pre-v2

This is legacy code, this will fail to load in v2.0 or later.

To make a command, make a class that extends `AbstractCommandClass`. This provides a simple safeguard against senders that do not match the types allowed or those without the needed permission, configurable inside the constructor.

```java
public class CommandClass extends AbstractCommandClass {
    public CommandClass(JavaPlugin plugin) {
        super("commandname");
        setPermission("command.commandName");
        allowPlayers();
    }

    public void run(CommandSource sender, CommandArgument args) {
        sender.sendMessage("&aHello World!");
    }
}
```

To register such a class, since `AbstractCommandClass` itself extends `TabExecutor`, you can use native Bukkit's way of binding commands.

```java
plugin.getCommand("commandName").setCommandExecutor(commandClass);
plugin.getCommand("commandName").setTabExecutor(commandClass);
```