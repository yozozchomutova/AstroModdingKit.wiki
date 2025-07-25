Physical form of item, links with <a href="https://github.com/yozozchomutova/AstroModdingKit/wiki/Item-Type-(Blueprint)">Item Type</a>.

# (Self) Physical Item
- **On Owner Changed** - Event, triggers when ??
- **On Item Unpacked** - Event, triggers when item is unpackged.
- **On Placed In Slot** - Event, triggers when item (self) is placed in slot somewhere.
- **On Spawned In Slot** - Event, triggers when *? item is spawned/created already in slot. ?*
- **On Emplaced In Slot** - Event, triggers when *? item is hovered over slot. ?*
- **On Unemplaced From Slot** - Event, triggers when *? item stops being hovered over slot. ?*
- **On Fully Emplaced** - Event, triggers when ??
- **On Released From Slot** - Event, triggers when item (self) is released from any slot.
- **On Released From Slot Safe** - Event, triggers when ??
- **On Dropped In World** - Event, triggers when *? item touches something when released. ?*
- **On Dropped In World Terrain** - Event, triggers when *? item touches terrain mesh when released. ?*
- **On Picked up From World** - Event, triggers when *? player picks item up from ground. ?*
- **On Failed to Pick Up from World** - Event, triggers when ??
- **On Start in World** - Event, triggers when ??
- **On Moved** - Event, triggers when player moves with item. Event won't trigger if item is placed in some slot and that slot moves (e.g. platform)
- **On Motion State Changed** - Event, triggers when ??
- **On Set Cardinal Direction** - Event, triggers when *? item rotates while being hovered over some slot. (north, east, south, west) ?*
- **On Replication Data Changed** - Event, triggers when ??
- **On Is Attached to Terrain Changed** - Event, triggers when ??

- ...
- **Printer Height** - Maximal top height of printer head, when item is being printed.
- **Tool Move Tier** - Tier / How item will be carried and placed in slots.
  - **1** - Backpack / Takes single slot / Placed in backpack slot.
  - **2** - Small / Takes 2 slots / Character will carry it in It's hands.
  - **3** - Large / Takes 4 slots (H pattern) / Can be moved, but not carried in hands.
  - **4** - XL / Takes like XL platform slots / Can be moved, but not carried in hands.
- ...
- **Is Movable** - *? Can be moved by player. ?*
- ...
- **Item World Scale** - Scale of item just being in world / unslotted.
- **Slot Scale** - Scale of item, when It's slotted.
- **Destroy when Drained** - Item destroys itself when it's amount/fullness hits 0.
- **Print Speed Override** - *? How fast item will be printed. ?*
- ...
- **Is Unslotable** - Item cannot be put on any slot.
- ...

## Item Component (inherited)
- **Item Type** - Linked <a href="">Item Type</a> to this physical item.

## Entity Link Component (inherited)
- ...
- **Entity Definition -> Components** - Idk what it does, but It's important for <a href="https://github.com/yozozchomutova/AstroModdingKit/wiki/Power-(PowerComponent,-ActorStreamingPowerNode)#actor-streaming-power-node">Actor Streaming Power Node Component</a>.
- ...

## Terrain Component (inherited)
- ...

## Gravity Component (inherited)
- ...

## Clickable Component (inherited)
- ...
- **Has Use Interaction By Default** - Check this, if you want to have interactable item (e.g thrusters). Nothing happens, when value is changed during runtime.
- ...
- **Use Action Requires Hold** - Player must hold to trigger action.
- ...
- **Default Use Context** - Type of use action. It just changes display text, no functional differences.
- ...

## Slots Component (inherited)
- ...

## Tooltip Component (inherited)
If you hover with mouse over the item, you see It's tooltip, which works like plane/2D square UI that always rotates to player camera (Also called as "Billboard").

- ...
- **Screen Offset** - X,Y position of tooltip anchor/2D point (Example: [X,Y] -> [0,-100] moves tooltip up).
- ...
- **Badge Color** - *? Color of item icon, visible in tooltip. ?*
- ...

## Procedural State (inherited)
- ...

# Updating Control Symbol (tooltip name, description, ...)
Through this node, you can update tooltip parameters on single physical item.

![image](https://github.com/user-attachments/assets/9e7c596c-711c-405f-8317-3a06230d4530)

You can get control symbol variables using this method.<br>
(Not Tested) You can also set them, but it will set for all new items of this item type.<br>
| **Fruit** here is **Item Type**. |
| - |

![image](https://github.com/user-attachments/assets/0f2f5ce4-f471-49b5-b753-609f9272b75a)

# Keyboard Input
Event graph won't trigger input events, when you press something on keyboard by default.<br>
Just go to **Physical Item -> Input -> Auto Receive Input** and set that from **Disabled** to **Player 0**.