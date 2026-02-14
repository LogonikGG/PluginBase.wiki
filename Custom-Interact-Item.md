# Custom Interact Items

**`CustomInteractItem` allows you to create items that behave like real objects instead of raw `ItemStack`s.**

**You no longer need to check display name, lore or `CustomModelData` inside events.**
**Instead, you receive an object and call its logic.**

---

## How it works

Normally, Bukkit gives you only an `ItemStack` in events:

```java
@EventHandler
public void onInteract(PlayerInteractEvent event) {
    ItemStack item = event.getItem();
}
```

You then have to manually detect what the item is.

**With PluginBase:**

```
ItemStack → CustomInteractItem → method call
```

The framework stores a persistent identifier inside the item and maps it back to a Java object.
Mapping happens every time you pass an ItemStack to `findItemByStack(...)`.
You work with Java objects instead of parsing item metadata.

---

## Core Classes

### `CustomInteractItemsManager`

Manager and registry of all custom items.

Responsibilities:

* stores registered items
* identifies items from `ItemStack`
* creates items
* dispatches events to the correct item

You usually create a service that extends it.

---

### `CustomInteractItem`

Abstract base class representing a single custom item.

Each item has:

* a unique string id
* a method to create the `ItemStack`
* optional interaction handlers

---

## Creating a Custom Item

### 1. Create a manager service

```java
public class CustomItemsService
        extends CustomInteractItemsManager<RustItem>
        implements PluginStartListener, Listener {

    public CustomItemsService() {
        super("rust"); // namespace/key inside item data, can be any
    }

    @Override
    public void start(ServicesLocator servicesLocator) {
        BlocksRegistry blocksRegistry =
                servicesLocator.getServiceOrThrow(BlocksRegistry.class);

        registerItem(new BuildItem(blocksRegistry));
    }

    @EventHandler(ignoreCancelled = true)
    public void onItemClick(PlayerInteractEvent event) {
        RustItem item = findItemByStack(event.getItem());
        if (item != null) {
            item.onAction(event);
        }
    }
}
```

This class must be registered in `BootstrapPlugin` via `serviceLocator.registerService(...)`.

---

### 2. Create an item

```java
public class BuildItem extends CustomInteractItem {

    private final BlocksRegistry blocksRegistry;

    public BuildItem(BlocksRegistry blocksRegistry) {
        super("build"); // unique id of the item
        this.blocksRegistry = blocksRegistry;
    }

    @Override
    public ItemStack createItem() {
        return new ItemStack(Material.WOODEN_AXE);
    }

    @Override
    public void onAction(PlayerInteractEvent e) {
        if (e.getAction() != Action.RIGHT_CLICK_BLOCK) return;

        Block clickedBlock = e.getClickedBlock();
        if (clickedBlock == null) return;

        RustBlock rustBlock = blocksRegistry.get(clickedBlock.getLocation());
        if (rustBlock == null) return;

        clickedBlock.setType(Material.AIR, false);
        e.setCancelled(true);
    }
}
```

Now this axe is no longer just an item — it is a `BuildItem` object.

---

## Giving the item to a player

```java
ItemStack item = customItemsService.createItem("build");
player.getInventory().addItem(item);
```

---

## Handling interactions

You can override any handler you need:

```java
public void onAction(PlayerInteractEvent e)
public void onAction(PlayerInteractEntityEvent e)
public void onAction(Player player)
// or create another abstraction with your method, and extend all items from it
```

The manager resolves the item and calls your logic.

---

## Checking items manually

```java
RustItem item = customItemsService.findItemByStack(stack);

if (item != null) {
    // this is one of your custom items
}
```

---

## Technical details

Items are identified using a persistent identifier stored inside the `ItemStack`
(using `PersistentDataContainer` on modern versions and NBT fallback on legacy versions).

