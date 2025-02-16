Control panels are interactable devices, allowing you to operate printers, chemistry labs, research chambers, and lot more...

**Control Panel** - Blueprint Actor
**Crackable Actor Component** - Component, Only one, No Transform, Only holds variables and events

Check <a href="">basic setup</a>, when you are creating new **Control Panel** blueprint.

# Control Panel
- ... - ??<br>
*(Variables in there are not usefull and are unknown...)*

# Crackable Actor Component
- **Cracking Speed** - How fast will control panel open/close animation be.
- **Method** - ??
- **Cracked Orientation Component** - ??
  - **Other Actor** - ??
  - **Component Property** - ??
- **Open Sound Event** - String, Sound to play when control panel opens to player.
- **Close Sound Event** - String, Sound to play when control panel closes to player.
- **Networking Policy** - *? Has to do something with COOP mode? ?*
- ... (Unknown...)
- **Cracked** - * ? Is opened ?*
- **Click to Close** - ??
- **Close on Unhandle Click** - Closes if left mouse button didn't hit anything (didn't hit UI interactable object or didn't triggered any event).
- ... (Unknown...)
- **Camera Space Offset** - Offset from the center, when control panel is opened. (Example XYZ: 260, 80, 0)
- ... (Unknown...)

# Basic Setup
## Prerequirements
- Control panel mesh/skeleton mesh
- Control panel animations/create animation blueprint (optional).
- Control panel UI/widget (optional, if you want some UI placed on top of it).
- New blueprint using **Control Panel** parent.

## Control Panel Blueprint
**(Self):**

**Skeletal Mesh (Inherited):**
- **Anim Class** - Your animation blueprint, if you have one.
- **Skeletal Mesh** - Your skeletal mesh.

**ControlPanelLight (Inherited):**
- **Intensity** - 7500, but It's really up to you.
- **Transform** - Move & Rotate to point it to front of the panel.

**Widget:** (Widget Component)
- **Transform** - Move,Rotate,Scale your UI.
- **Widget Class** - Your widget blueprint.
- **Draw Size** - Values should be same as size of widget UI.
- **Receive Hardware Input** - True, if you want interactable UI.
- **Background Color** - Optional, if you want background color (**002EB1FF** Hex sRGB, that other control panels uses).

**WidgetInteraction:** (Widget Interaction Component) (If you want interactable UI)
- **Trace Channel** - Clickable.
- **Interaction Source** - Mouse.

**CrackedOrientation:** (Scene Component)
- **Transform** - Rotation [X,Y,Z] = [0,0,180]

**CrackableActorComponent (Inherited):**
- **Method** - Hover Face Camera
- **Cracked Orientation Component**
  - **Component Property** - "*CrackedOrientation*"
- **Open Sound Event** - "*play_generic_controlpanel_open*"
- **Close Sound Event** - "*play_generic_controlpanel_close*"
- **Click to Close** - False
- **Close on Unhandled Click** - Panel will close, if player's mouse click doesn't trigger any event/UI.
- **Examinable** - True
- **Cracks Only on Examine** - True
