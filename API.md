# API

> Applies to all versions. The package and the entry points are the same everywhere; the base class of `CAStacksBase` and the death-drop hook depend on the loader (both are shown below).

Armor Cosmetic has a small Java API in the package `com.skd.armorcosmetic.api`. Add the Armor Cosmetic JAR for your Minecraft version and loader as a compile dependency; the source of every build is on its branch of [codex-skd/armor-cosmetic](https://github.com/codex-skd/armor-cosmetic).

## Getting a player's cosmetic inventory

```java
import com.skd.armorcosmetic.api.CosArmorAPI;
import com.skd.armorcosmetic.api.inventory.CAStacksBase;

CAStacksBase stacks = CosArmorAPI.getCAStacks(player.getUUID());        // server side
CAStacksBase view   = CosArmorAPI.getCAStacksClient(player.getUUID());  // client side, read only
```

| Method | Side | Notes |
|---|---|---|
| `CosArmorAPI.getCAStacks(UUID)` | Server | The real inventory. Changes are saved and sent to every client. Loads the player's data if needed. |
| `CosArmorAPI.getCAStacksClient(UUID)` | Client | The copy received from the server. Read it only: changes made here are not sent to the server. |

## CAStacksBase

The inventory has **4 slots**:

| Index | Slot |
|---|---|
| 0 | Feet |
| 1 | Legs |
| 2 | Chest |
| 3 | Head |

Methods available on every build:

| Method | Description |
|---|---|
| `int getSlots()` | Number of slots (4). |
| `ItemStack getStackInSlot(int slot)` | The cosmetic item in a slot. |
| `void setStackInSlot(int slot, ItemStack stack)` | Replaces the cosmetic item in a slot. |
| `boolean isSkinArmor(int slot)` / `void setSkinArmor(int slot, boolean value)` | The per-slot skin toggle (see [Cosmetic inventory](Cosmetic-Inventory#skin-toggles-per-slot)). |
| `boolean isHidden(String modid, String identifier)` | See [Hiding other mods' items](#hiding-other-mods-items). |
| `boolean setHidden(String modid, String identifier, boolean hide)` | Returns `true` if the value changed. |
| `void forEachHidden(BiConsumer<String, String> consumer)` | Iterates over every hidden `(modid, identifier)` pair. |
| `CompoundTag serializeNBT(HolderLookup.Provider)` / `void deserializeNBT(HolderLookup.Provider, CompoundTag)` | Save format used for the `.cosarmor` file. |

### Base class per build

| Build | `CAStacksBase` |
|---|---|
| NeoForge 1.21.1, 26.1.2, 26.2 (all 26.2 builds) | Extends NeoForge's `net.neoforged.neoforge.items.ItemStackHandler`, so the methods of that class are also available. |
| Forge 1.21.1 and 26.1.2 | Extends Forge's `net.minecraftforge.items.ItemStackHandler`, so the methods of that class are also available. |
| NeoForge 26.3, Forge 26.2 and 26.3, and every Fabric build | Standalone class with only the methods listed above. |

Use only the methods in the first table if your code must work on every build.

## Hiding other mods' items

Each player also has a set of **hidden flags**: `(modid, identifier)` pairs that are saved with the cosmetic inventory and sent to every client. Armor Cosmetic does not use them itself; they let another mod store "hide this item of mine" choices per player (for example for an accessory slot).

```java
// server side: hide the "backpack" item of the mod "mymod" for this player
CosArmorAPI.getCAStacks(player.getUUID()).setHidden("mymod", "backpack", true);

// client side, while rendering:
boolean hidden = CosArmorAPI.getCAStacksClient(player.getUUID()).isHidden("mymod", "backpack");
```

## Death drops

Armor Cosmetic fires a hook just before it drops a dead player's cosmetic items (only when they would be dropped, see [Death and storage](Death-and-Storage)). Cancel it to keep the items in the cosmetic slots.

**NeoForge** (all versions): `com.skd.armorcosmetic.api.event.CosArmorDeathDrops` is a cancellable event on `NeoForge.EVENT_BUS`.

```java
NeoForge.EVENT_BUS.addListener((CosArmorDeathDrops event) -> {
    Player player = event.getEntityPlayer();
    CAStacksBase stacks = event.getCAStacks();
    if (shouldKeep(player)) {
        event.setCanceled(true);
    }
});
```

**Forge 1.21.1**: `com.skd.armorcosmetic.api.event.CosArmorDeathDrops` is a cancellable event on `MinecraftForge.EVENT_BUS`.

```java
MinecraftForge.EVENT_BUS.addListener((CosArmorDeathDrops event) -> {
    if (shouldKeep(event.getEntityPlayer())) {
        event.setCanceled(true);
    }
});
```

**Forge 26.1.2, 26.2 and 26.3** (EventBus 7): `CosArmorDeathDrops` is a record event with its own cancellable bus, `CosArmorDeathDrops.BUS`. A listener that returns `true` cancels the drop.

```java
CosArmorDeathDrops.BUS.addListener((CosArmorDeathDrops event) -> {
    return shouldKeep(event.getEntityPlayer()); // true = cancel
});
```

**Fabric** (all versions): `CosArmorDeathDrops.EVENT` is a Fabric API event. Return `false` to cancel; the first listener that returns `false` wins.

```java
CosArmorDeathDrops.EVENT.register((player, stacks) -> !shouldKeep(player));
```
