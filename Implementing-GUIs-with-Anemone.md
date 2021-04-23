## Implementation

To start creating GUIs using Anemone, you have to create a new class, and this class should extend [`io.github.bluelhf.anemone.gui.Anemone`](https://bluelhf.github.io/Anemone/io/github/bluelhf/anemone/gui/Anemone.html).  
For this example, we'll be creating a simple paginated GUI with wool blocks inside it.

We start with a basic subclass definition:
```java
public class WoolAnemone extends Anemone {
    
}
```

Now, we're required to override the `getTemplate` and `itemFor` methods. Let's begin by talking about templates in general:
### What are templates?  
Templates are how you tell Anemone what type of item should go in which slot in your GUI, along with what kind of GUI it should create.  
Anemone provides the `itemFor` method with the character in the template that it wants to create an item at.

In the snippet below, we define our template as having three rows, each with 9 elements. Most of these are the character `x` - that represents our wool items. You could use any character you want, but I just chose `x`. We also have `<` and `>` for the back and next buttons respectively.
```java
public class WoolAnemone extends Anemone {
    @Override
    public @NotNull List<String> getTemplate() {
        return Arrays.asList(
                "xxxxxxxxx",
                "xxxxxxxxx",
                "<xxxxxxx>"
        );
    }
}
```

Next, we need to implement the `itemFor` method: Anemone doesn't yet know what it should put in the GUI when it sees an `x` in the template, for example. We'll tell it that using this method.

A great tool we'll be using here is the `Items` builder, embedded within Anemone. It can be used to create item stacks without the mess of having to set and get the item meta constantly. You can learn more about Items on its [javadocs page](https://bluelhf.github.io/Anemone/io/github/bluelhf/anemone/util/Items.html).

What we'll be telling Anemone is essentially:
- When you see 'x' in the template, place a coloured wool called "I am a piece of wool!" in the slot.
- When you see '>' in the template, place an arrow called "Next" in the slot.
- When you see '<' in the template, place a feather called "Back" in the slot.
- If you see something unexpected, place air in the slot.
```java
public class WoolAnemone extends Anemone {
    // ...
    @Override
    public @NotNull ItemStack itemFor(Index index, ViewContext context) {
        Material[] wools = Tag.WOOL.getValues().toArray(Material[]::new);
        switch (index.getChar()) {
            case 'x':
                return Items.of(wools[index.getTotalIndex() % wools.length])
                        .modifyMeta(meta -> meta.displayName(Component.text("I am a piece of wool!")))
                        .build();
            case '>':
                return Items.of(Material.ARROW)
                        .modifyMeta(meta -> meta.displayName(Component.text("Next")))
                        .build();
            case '<':
                return Items.of(Material.FEATHER)
                        .modifyMeta(meta -> meta.displayName(Component.text("Back")))
                        .build();
            default:
                return Items.of(Material.AIR).build();
        }
    }
    // ...
}
```

You'll notice Anemone provides us with both an [Index](https://bluelhf.github.io/Anemone/io/github/bluelhf/anemone/gui/Index.html) and a [ViewContext](https://bluelhf.github.io/Anemone/io/github/bluelhf/anemone/gui/ViewContext.html). Let's go over both of those before we continue.

### View Contexts and Indices

#### View Contexts  
A view context represents the inventory that is currently open to a player, the player that the inventory is open to, and the page the inventory is on. They are the layer between Anemone and Minecraft, and are a crucial part of how Anemone operates. View contexts also have methods to go to the next, previous, or first page, along with updating the GUI!

#### Indices  
An index stores information about which slot is being handled currently. It has a lot of useful information, namely the following:
- **The total index.** That is to say, the slot number, including all of the previous pages
- **Which character is at this slot in the Anemone's template**
- **How many times that character has appeared, including previous pages.** This is calculated using the amount of times that character appears per page, the page number of the view context, and the current slot within the page
- **The page that the view context is on.** This is mostly for convenience, and is also available in the ViewContext itself

### Making our GUI usable

The last step to creating our GUI system is to add a click event. Anemone makes this really easy for us! We simply override the [`Anemone#onClick(Index, ViewContext, InventoryClickEvent)`](https://bluelhf.github.io/Anemone/io/github/bluelhf/anemone/gui/Anemone.html#onClick(io.github.bluelhf.anemone.gui.Index,io.github.bluelhf.anemone.gui.ViewContext,org.bukkit.event.inventory.InventoryClickEvent)) method! This allows us to, for example, go to the next page when the Next button is clicked:
```java
public class WoolAnemone extends Anemone {
    // ...
    @Override
    protected void onClick(Index index, ViewContext context, InventoryClickEvent event) {
        event.setCancelled(true);
        switch (index.getChar()) {
            case '>':
                context.next();
                break;
            case '<':
                context.previous();
                break; // Technically unnecessary, but looks nice :)
        }
    }
    // ...
}
```

### Additional Notes
**Anemone also supports custom inventory titles, along with drag, open, and close events. All events are called automagically, and you don't need to explicitly register them. For usage details on these, look at the [Javadocs for the Anemone class](https://bluelhf.github.io/Anemone/io/github/bluelhf/anemone/gui/Anemone.html)**

## Registration

To use Anemone, it must be initialised using your plugin instance, and all of the anemones you wish to open to players must be instantiated and registered via the [Anemones class](https://bluelhf.github.io/Anemone/io/github/bluelhf/anemone/Anemones.html).

A good place to register everything is in your plugin's `onEnable` method:
```java
@Override
public void onEnable() {
    Anemones.init(this);
    Anemones.register(new WoolAnemone()); // If your Anemone has a default constructor, you can also just provide the class here.
    //Anemones.register(new YourOtherAnemone());
}
```

Anemone will automatically close once all of the plugin instances that it has been initialised with are shut down.

## Operation

To open an Anemone to a human entity, you can simply use the [`Anemones#open(HumanEntity, @NotNull Class<? extends Anemone>)`](https://bluelhf.github.io/Anemone/io/github/bluelhf/anemone/Anemones.html#open(org.bukkit.entity.HumanEntity,java.lang.Class)) method. This method  returns the created ViewContext.

As an example, you could open WoolAnemone to all players like this:
```java
for (Player player : Bukkit.getOnlinePlayers()) {
    Anemones.open(player, WoolAnemone.class);
}
```
**Remember: This only works because we registered our WoolAnemone earlier!**