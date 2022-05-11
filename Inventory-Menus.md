The menus were designed to be as simple as possible, while also providing a good amount of customization. The entire GUI system can be broken down to 2 classes, the class where the inventory is handled (`GuiModel`) and the class where the items themselves are handled (`GuiElement`).

The system is (clearly) inspired by the React library for Web Dev, as... I was learning web dev at the time I designed this library.

I think it is the best to learn by example.
So in this page, we're going to create a menu with a button that increments its lore as you click it.

### Getting Started
No need to sugarcoat anything with massive builders, just do a single constructor:
```java
// For other inventory types (type, name)
final GuiModel model = new GuiModel(InventoryType.SOMETHING, "&cCounter Menu");

// For double-chest inventories: (size, name)
final GuiModel model = new GuiModel(9, "&cCounter Menu");
```

### Creating elements
An item inside the model is called a Gui Element. Each element only belongs in one slot, and can not be cloned. Even if you want many slots to have the same exact item, it's still necessary to create that many elements.

GuiElement natively is an abstract class for further implementations by the developer, kinda similar to the concept of `React.Component`.  It also takes a type parameter, which will be the "temporary data" held for the element itself, also called a "state".

The only required abstract method for the class is `render()`. All others are available for further customizations.

Last but not least, `GuiElement`'s constructors take an initial state, with an optional argument called "props". In Java words, props is just a Map<String, Object>. I have never used props myself. I don't know how to use it properly either.

For the sake of an example, let this be the counter element we were talking about. It will have to take the type parameter Integer for counting.

This example uses another class called `ItemStackBuilder` inside the library for constructing item stacks in a builder. Nothing special about that that's worth mentioning.
```java
// Initial state = 0. No clicks yet.
final GuiElement<Integer> counter = new GuiElement<>(0) {
    // Where the magic is handled.
    @Override
    public void handleClick(final InventoryClickEvent event) {
        // This is called every time a player clicks on this element.
        // By default, the handleClick is just a method to cancel the event.
        // We're just overriding it.
        event.setCancelled(true);
        this.setState(this.getState() + 1); // Add to the counter.
    }

    // This method is required.
    // This is called every time props or state is updated, or via #forceUpdate().
    @Override
    public ItemStack render() {
        return ItemStackBuilder.of(Material.PAPER)
            .name("&e&lCounter")
            .lore("&7You clicked this " + this.getState() + " times!");
            .build();
    }
};
```

### Putting Elements onto the Model
Simple enough. Does not mean to
```java
// (slot, element)
model.mount(4, counter);
```

### The model isn't opening itself
```java
model.open(player);
```

### What else?
`GuiElement`s also have weird methods for other stuff like `elementWillUnmount()` for when the model is closed or some other element replaces it, or `elementWillUpdate()` for catching and validating updates (when states & props change), `elementDidUpdate()` for when the element already updated and some more.
I don't remember, let the IDE auto-complete.

If you're not developing with an IDE,... man. Please don't hurt yourself.