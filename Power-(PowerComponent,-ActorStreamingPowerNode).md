# Power Component
Component, that allows you to store, consume or produce power in power network. If you have <a href="https://github.com/yozozchomutova/AstroModdingKit/wiki/Slots-(Child-Slot-Component)#power-cable-slot">power slots</a>, check **Actor Streaming Power Node Component**.

Component parameters:
- **Storage Capacity** - How many units of power can item store.
- **Discharge Rate** - Maximum amount of units of power, it can DISCHARGE at the time. (per second)
- **Charge Rate** - Maximum amount of units of power, it can CHARGE at the time. (per second)
- **Current Carge Rate** - *? Do not set in editor, you can change it in runtime. Tells how much power it charges per second. ?*
- ...
- **Discrete Delta** - Every *\<value>* units of power charged/discharged will result in notify/ping/beep sound. (Example: Your item has **Storage Capacity** 500 and **Discrete Delta** 50. You let it fully charge. It will beep/notify 10 times, at: 50, 100, 150, 200, 250, 300, 350, 400, 450, 500)
- ...
- 

# Actor Streaming Power Node
Component, that takes and redistributes power to all other <a href="https://github.com/yozozchomutova/AstroModdingKit/wiki/Slots-(Child-Slot-Component)#power-cable-slot">power slots</a>. Use this component if you are using power slots in your <a href="https://github.com/yozozchomutova/AstroModdingKit/wiki/Physical-Item-(Blueprint)">physical item</a>.

<TODO>