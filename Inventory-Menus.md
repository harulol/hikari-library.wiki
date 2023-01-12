The menus were designed to be as simple as possible, while also providing a good amount of customization. The entire GUI system can be broken down to 2 classes, the class where the inventory is handled (`GuiModel`) and the class where the items themselves are handled (`GuiComponent`).

The system is (clearly) inspired by the React library for Web Dev, as... I was learning web dev at the time I designed this library.

I think it is the best to learn by example.
So in this page, we're going to create a menu with a button that increments its lore as you click it.

## Getting Started
Use one of the available constructors to create a model to operate on:
```java
// For other inventory types (type, name)
final GuiModel model = new GuiModel(InventoryType.SOMETHING, "&cCounter Menu");

// For double-chest inventories: (size, name)
final GuiModel model = new GuiModel(9, "&cCounter Menu");
```

### Creating elements
An item inside the model is called considered a component. Each component belongs in **only** one slot, and can not and should not be cloned. Even if you want many slots to have the same exact item, it's still necessary to create that many components.

`GuiComponent` natively is an abstract class for further implementations by the developer, kinda similar to the concept of `React.Component`.  It also takes a type parameter, which will be the "temporary data" held for the element itself, also called a "state".

The only required abstract method for the class is `render()`. All others are available for further customizations.

Last but not least, `GuiElement`'s constructors also take an optional initial state.

For the sake of an example, let this be the counter element we were talking about. It will have to take the type parameter Integer for counting.

This example uses another class called `ItemStackBuilder` inside the library for constructing item stacks in a builder. Nothing special about that that's worth mentioning.
```java
// Initial state = 0. No clicks yet.
final GuiComponent<Integer> counter = new GuiComponent<Integer>(0) {
    // Where the magic is handled.
    @Override
    public void handleClick(final InventoryClickEvent event) {
        // This is called every time a player clicks on this element.
        // By default, the handleClick is just a method to cancel the event.
        // We're just overriding it.
        event.setCancelled(true);

        // this.setState() can take an instance of the state type,
        // or an update function that provides you the previous (current) state that returns the new state
        this.setState(prevState -> prevState + 1); // Add to the counter.
    }

    // This method is required.
    // This is called every time the state is updated, or via #forceUpdate().
    @Override
    public ItemStack render() {
        return ItemStackBuilder.of(Material.PAPER)
            .name("&e&lCounter")
            .lore("&7You clicked this " + this.getState() + " times!")
            .build();
    }
};
```

Then you should now mount the component on the actual model.
Only when this is invoked that lifecycle hooks like `componentDidMount()` will be invoked.

```java
// (slot, element)
model.mount(4, counter);
```

You can now open the model to the player. By default, calling `open()` will force update and re-render every item in the inventory.
```java
model.open(player);
```

<details>
<summary>Result</summary>

![Result of the counter GUI](https://i.imgur.com/NlvqXcr.gif)
</details>

### Lifecycle Hooks
You saw this just now, but if you haven't worked with React, you might not know what it's used for in here.

When you create the component with `new`, the constructor is obviously invoked first.

When the component is first mounted on the model, `render()` will be called. If this method throws an error anywhere, `componentDidCatch(Exception)` will be called as a way for you to handle exceptions. If everything went smoothly, `componentDidMount()` will then be invoked.

If anything invokes `#setState()` on your component with a different state value, then `shouldComponentUpdate()` will be called. If this method then returns `true`, only then the component is updated on the model. After `render()` is invoked again to retrieve the new re-rendered item, `componentDidUpdate()` will be invoked for you to handle anything necessary every update.

But, if `#forceUpdate()` is invoked, `shouldComponentUpdate()` will not be called, but `render()` and `componentDidUpdate()` will be sequentially invoked.

And last but not least, if any of the `render()` method throws an error while updating, `componentDidCatch()` will be invoked and the item will not be updated on the model.

## Example - Simple Keyboard

Not satisfied? You want me to make more stuff showcasing how to use this library? Well, I got you fam. Let's make a simple keyboard that you can type letters in, and then export it for the player to say. We'll also be trying to extend more from `GuiComponent` in this too.

Let's make the model first. It is quite a big model.
```java
final GuiModel model = new GuiModel(54, "&8&lCute Keyboard");
```

We would have a lot of duplications if we make 28 `GuiComponent` to represent our keys as each letter. So we can refactor it into a new class that `extends GuiComponent`.
```java
// We extend GuiComponent, but since we don't need to manage
// states and updates for the keys on the keyboard.
//
// The type of the state can be Void or just plain Object to indicate
// that you have no desire to update the state.
public class LetterComponent extends GuiComponent<Void> {

    private final char key;
    private final GuiComponent<String> component;

    // We take in the char, for the letter this key represents.
    // And the component that supposedly displays what we have typed so far.
    // This component is the one that we want to update.
    public LetterComponent(final char c, final GuiComponent<String> component) {
        this.key = c;
        this.component = component;
    }

    // What happens when we hit this key?
    // We have to append it to the end of the String GuiComponent.
    @Override
    public void handleClick(final @NotNull InventoryClickEvent event) {
        event.setCancelled(true); // Just don't let the user take the item out.
        this.component.setState(s -> s + this.key); // Append at the end.
    }

    @Override
    public ItemStack render() {

        // Since some letters we have are spaces and new lines. We can't directly show
        // them so we will compute a name for the char right here.
        final String name;
        switch(this.key) {
            case ' ':
                name = "Space";
                break;
            case '\n':
                name = "New Line";
                break;
            default:
                name = String.valueOf(this.key);
                break;
        }
            
        return ItemStackBuilder.of(Material.WOOD_BUTTON)
            .name("&e&l" + name)
            .build();

    }

}

```

Next, we need a component to display what we have already typed. This will also be passed and injected into `LetterComponent`s.
```java
// We create the text component so that we can pass it into the LetterComponent
// constructors.
// Initial string is empty so that getState() never yields null.
final GuiComponent<String> textComponent = new GuiComponent<String>("") {

    // We can add a handler that clears the text when this exact
    // component is clicked too!
    @Override
    public void handleClick(final @NotNull InventoryClickEvent event) {
        event.setCancelled(true);
        this.setState(""); // No need for updater function since it's a static value.
    }

    @Override
    public ItemStack render() {
        // Split into lines so the "Enter" or "NewLine" button works.
        final String[] lines = Arrays.stream(this.getState().split("\n"))
            .map(s -> "&7" + s) // Color code it so it looks gray instead of the weird italic purple.
            .toArray(String[]::new);

        return ItemStackBuilder.of(Material.PAPER)
            .name("&e&lText")
            .lore(lines) // Spread lines into lore as lore accepts variable parameters.
            .build();
    }
            
};

// Put the component on the model.
model.mount(4, textComponent);
```

Since we now have something to display, we can create the `LetterComponent`s now.
```java
final char[] alphabet = "abcdefghijklmnopqrstuvwxyz \n".toCharArray();
for(int i = 9; i < 9 + alphabet.length; i++) {
    // Start at slot 9, which is the first slot in the second row.
    model.mount(i, new LetterComponent(alphabet[i - 9], textComponent));
}
```

The basic alphabet is now done. We just have to add a listener to do something when the player closes the GUI. This is done via `#onClose(Runnable)` on the `GuiModel`.
```java
model.onClose(() -> player.chat(textComponent.getState()));
model.open(player);
```

<details>
<summary>Results</summary>

![Keyboard GUI](https://i.imgur.com/OIEObTY.gif)

When you close the GUI:

![CloseRunnable](https://i.imgur.com/OahJi2x.gif)

</details>