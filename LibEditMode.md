### LibEditMode:AddFrame(_frame, callback, default_)

Register a frame to be controlled by the Edit Mode.

* `frame`: frame widget to be controlled
* `callback`: callback that triggers whenever the frame has been repositioned
* `default`: table containing the default position of the frame

The `default` table must contain the following entries:

* `point`: relative anchor point, e.g. `"CENTER"` _(string)_
* `x`: horizontal offset from the anchor point _(number)_
* `y`: vertical offset from the anchor point _(number)_

***

### LibEditMode:AddFrameSettings(_frame, settings_)

Register extra settings that will be displayed in a dialog attached to the frame in the Edit Mode.

* `frame`: frame widget already registered with [AddFrame](#libeditmodeaddframeframe-callback-default)
* `settings`: table containing [SettingObject](ObjectTypes#settingobject) entries _(table, number indexed)_

***

### LibEditMode:AddFrameSettingsButton(_frame, data_)

Register extra buttons that will be displayed in a dialog attached to the frame in the Edit Mode.

* `frame`: frame widget already registered with [AddFrame](#libeditmodeaddframeframe-callback-default)
* `data`: table containing [ButtonObject](ObjectTypes#buttonobject) entries _(table, number indexed)_

***

### LibEditMode:RegisterCallback(_event, callback_)

Register extra callbacks whenever an event within the Edit Mode triggers.

* `event`: event name _(string)_
* `callback`: function that will be triggered with the event _(function)_

Possible events:

* `enter`: triggered when the Edit Mode is entered
* `exit`: triggered when the Edit Mode is exited
* `layout`: triggered when the Edit Mode layout is changed (which also occurs at login)

***

### LibEditMode:GetActiveLayoutName()

Returns the active Edit Mode layout name.

***

### LibEditMode:IsInEditMode()

Returns whether the Edit Mode is currently active.

***

### LibEditMode:TriggerCallback(_frame[, ...]_)

Internal method used to trigger callbacks for registered frames.  
Not to be confused with the callbacks registered with [RegisterCallback](#libeditmoderegistercallbackevent-callback).

* `frame`: registered frame to trigger callbacks for
* `...`: variable arguments passed to the internal callback logic

***

### LibEditMode:GetFrameDefaultPosition(_frame_)

Returns the default position table registered with the frame.

* `frame`: registered frame to return positions for

Returns:

* `defaultPosition`: table registered with the frame in [AddFrame](#libeditmodeaddframeframe-callback-default) _(table)_

***

### LibEditMode:GetFrameSettings(_frame_)

Returns the settings table defined for the registered frame.

* `frame`: registered frame to return settings table for

Returns:

* `settings`: table containing [SettingObject](ObjectTypes#settingobject) entries _(table)_

***

### LibEditMode:GetFrameButtons(_frame_)

Returns the buttons table defined for the registered frame.

* `frame`: registered frame to return buttons table for

Returns:

* `data`: table containing [ButtonObject](ObjectTypes#buttonobject) entries _(table)_

***

### LibEditMode.SettingType

Convenient shorthand for `Enum.EditModeSettingDisplayType`.

***

### LibEditMode:CreatePool(_kind, creationFunc[, resetterFunc_])

Internal method for creating a pool.  
It's functionally equivalent to SharedXML/Pools.lua's `ObjectPoolMixin`, except `Acquire` can pass a parent frame.

* `kind`: unique identifier _(string|number)_
* `creationFunc`: function that will be called when a new object is acquired.
* `resetterFunc`: optional function that will be called when an object is released.

***

### LibEditMode:GetPool(_kind_)

Internal method for retreiving a registered pool.

* `kind`: pool identifier _(string|number)_

Returns:

* `pool`: object representing the pool, inheriting all methods of SharedXML/Pools.lua's `ObjectPoolMixin`.

***

### LibEditMode:ReleaseAllPools()

Internal method for releasing all objects in all pools. Calls `resetterFunc` on each object.

***

### LibEditMode:CreateDialog()

Internal method used to initialize the dialog frame.  
Replicates the look of the EditModeSystemSettingsDialog template without re-using tainted logic.
