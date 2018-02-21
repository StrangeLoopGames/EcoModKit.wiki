#### World Object States
All world objects include these built-in states:
* Using - Someone is currently interacting with the object (UI is open)
* Enabled - The object can operate but might not be 'operating' (typically determined by room/power requirements)
* Operating - currently doing something (Crafting, providing light, generating electricity etc)

#### Animation Controller (7.2+)

Animation Controllers in World Objects now automatically get their parameters bound to WorldObject events if named correctly. Here is a list of available names:

- World Object States
  - bool - Using, Enabled, Operating
  - trigger - OnEnabled, OnDisabled, OnEnableOperating, OnDisableOperating, OnEnableUsing, OnDisableUsing
- World Object Custom States - a **bool** animated state named "Example" would get bound to:
  - Example (bool) - stays in sync with the animated state
  - OnEnableExample (trigger) - fires when changing false to true
  - OnDisableExample (trigger) - fires when changing true to false
- World Object Custom States - a **float** animated state named "Example" would get bound to:
  - Example (float) - stays in sync with the float

#### Unity Events