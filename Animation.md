#### World Object States
All world objects include these built-in states:
* Using - Someone is currently interacting with the object (UI is open)
* Enabled - The object can operate but might not be 'operating' (typically determined by room/power requirements)
* Operating - currently doing something (Crafting, providing light, generating electricity etc)

#### Animation Controller (7.2+)

Animation Controllers in World Objects now automatically get their parameters bound to WorldObject events if named correctly. Here is a list of available names:

* bool - Using, Enabled, Operating
* trigger - OnEnabled, OnDisabled, OnEnableOperating, OnDisableOperating, OnEnableUsing, OnDisableUsing

World Objects can also be configured with "AnimatedStates" with custom names.

A bool animated state named "Example" would get bound to:
* bool - Example - stays in sync with the animated state
* trigger - OnEnableExample - fires when changing false to true
* trigger - OnDisableExample - fires when changing true to false

A float animated state named "Example" would get bound to:
* float - Example - stays in sync with the float

#### Unity Events