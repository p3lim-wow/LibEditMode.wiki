### LibEditMode:AddFrame(_frame, callback, default[, name]_) ![](https://img.shields.io/badge/function-blue)

Register a frame to be controlled by the Edit Mode.

* `frame`: frame widget to be controlled
* `callback`: callback that triggers whenever the frame has been repositioned
* `default`: table containing the default position of the frame
* `name`: optional name of the system, defaults to the frame's `editModeName` field or its global name _(string)_

The `default` table must contain the following entries:

* `point`: relative anchor point, e.g. `"CENTER"` _(string)_
* `x`: horizontal offset from the anchor point _(number)_
* `y`: vertical offset from the anchor point _(number)_

The `default` table can optionally contain the following entries:

* `precision`: number of decimal places the `x` and `y` offsets are rounded to whenever the frame is moved, defaults to `0` (whole numbers) _(number)_

Rounding only applies to the offsets, so an offset of whole numbers is only pixel perfect if the anchor points of both the frame and its parent also align with the pixel grid. For true pixel alignment on retail, use `SetRoundLayoutToNearestPixel` on the frame.

***

### LibEditMode:AddFrameSettings(_frame, settings_) ![](https://img.shields.io/badge/function-blue)

Register extra settings that will be displayed in a dialog attached to the frame in the Edit Mode.

* `frame`: frame widget already registered with [AddFrame](#libeditmodeaddframeframe-callback-default-name-)
* `settings`: table containing [SettingObject](Types#settingobject) entries _(table, number indexed)_

***

### LibEditMode:EnableFrameSetting(_frame, settingName_) ![](https://img.shields.io/badge/function-blue)

Enables a setting on a frame.

* `frame`: frame widget already registered with [AddFrame](#libeditmodeaddframeframe-callback-default-name-)
* `settingName`: a setting already registered with [AddFrameSettings](#libeditmodeaddframesettingsframe-settings-)

Only the visibility and enabled state of the settings are refreshed, use [RefreshFrameSettings](#libeditmoderefreshframesettingsframe-settings-) to also refresh their values.

This replaces the setting's `disabled` field, including a `disabled` function.

***

### LibEditMode:DisableFrameSetting(_frame, settingName_) ![](https://img.shields.io/badge/function-blue)

Disables a setting on a frame.

* `frame`: frame widget already registered with [AddFrame](#libeditmodeaddframeframe-callback-default-name-)
* `settingName`: a setting already registered with [AddFrameSettings](#libeditmodeaddframesettingsframe-settings-)

Only the visibility and enabled state of the settings are refreshed, use [RefreshFrameSettings](#libeditmoderefreshframesettingsframe-settings-) to also refresh their values.

This replaces the setting's `disabled` field, including a `disabled` function.

***

### LibEditMode:AddFrameSettingsButton(_frame, data_) ![](https://img.shields.io/badge/function-blue)


> :warning: Deprecated. Please use [`LibEditMode:AddFrameSettingsButtons(frame, buttons)`](#libeditmodeaddframesettingsbuttonsframe-buttons-) instead.

Register extra button that will be displayed in a dialog attached to the frame in the Edit Mode.

* `frame`: frame widget already registered with [AddFrame](#libeditmodeaddframeframe-callback-default-name-)
* `data`: [ButtonObject](Types#buttonobject) _(table)_

***

### LibEditMode:AddFrameSettingsButtons(_frame, buttons_) ![](https://img.shields.io/badge/function-blue)

Register extra buttons that will be displayed in a dialog attached to the frame in the Edit Mode.

* `frame`: frame widget already registered with [AddFrame](#libeditmodeaddframeframe-callback-default-name-)
* `buttons`: table containing [ButtonObject](Types#buttonobject) entries _(table, number indexed)_

***

### LibEditMode:RefreshFrameSettings(_frame[, settings]_) ![](https://img.shields.io/badge/function-blue)

Refresh the dialog attached to the frame.

* `frame`: frame widget already registered with [AddFrame](#libeditmodeaddframeframe-callback-default-name-)
* `settings`: optional table containing settings already registered with [AddFrameSettings](#libeditmodeaddframesettingsframe-settings-) _(table, number indexed)_

If `settings` is provided, the values of those settings are refreshed, along with the visibility and enabled state of all settings. An empty table does nothing.  
If `settings` is omitted, the whole dialog is rebuilt, e.g. after replacing the settings with [AddFrameSettings](#libeditmodeaddframesettingsframe-settings-).

***

### LibEditMode:AddSystemSettings(_systemID, settings[, subSystemID]_) ![](https://img.shields.io/badge/function-blue)

Register extra settings for a Blizzard system, it will be displayed in an dialog attached to the system's dialog in the Edit Mode.

* `systemID`: the ID of a system registered with the Edit Mode. See [`Enum.EditModeSystem`](https://warcraft.wiki.gg/wiki/EDIT_MODE_LAYOUTS_UPDATED).
* `settings`: table containing [SettingObject](Types#settingobject) entries _(table, number indexed)_
* `subSystemID`: optional ID of a subsystem of a system registered with the Edit Mode. See [`Enum.EditMode...SystemIndices`](https://github.com/Gethe/wow-ui-source/blob/live/Interface/AddOns/Blizzard_APIDocumentationGenerated/EditModeManagerConstantsDocumentation.lua).

***

### LibEditMode:EnableSystemSetting(_systemID, settingName[, subSystemID]_) ![](https://img.shields.io/badge/function-blue)

Enables a setting on a system.

* `systemID`: the ID of a system registered with the Edit Mode. See [`Enum.EditModeSystem`](https://warcraft.wiki.gg/wiki/EDIT_MODE_LAYOUTS_UPDATED).
* `settingName`: a setting already registered with [AddSystemSettings](#libeditmodeaddsystemsettingssystemid-settings-subsystemid-)
* `subSystemID`: optional ID of a subsystem of a system registered with the Edit Mode. See [`Enum.EditMode...SystemIndices`](https://github.com/Gethe/wow-ui-source/blob/live/Interface/AddOns/Blizzard_APIDocumentationGenerated/EditModeManagerConstantsDocumentation.lua).

Only the visibility and enabled state of the settings are refreshed, use [RefreshSystemSettings](#libeditmoderefreshsystemsettingssystemid-settings-subsystemid-) to also refresh their values.

This replaces the setting's `disabled` field, including a `disabled` function.

***

### LibEditMode:DisableSystemSetting(_systemID, settingName[, subSystemID]_) ![](https://img.shields.io/badge/function-blue)

Disables a setting on a system.

* `systemID`: the ID of a system registered with the Edit Mode. See [`Enum.EditModeSystem`](https://warcraft.wiki.gg/wiki/EDIT_MODE_LAYOUTS_UPDATED).
* `settingName`: a setting already registered with [AddSystemSettings](#libeditmodeaddsystemsettingssystemid-settings-subsystemid-)
* `subSystemID`: optional ID of a subsystem of a system registered with the Edit Mode. See [`Enum.EditMode...SystemIndices`](https://github.com/Gethe/wow-ui-source/blob/live/Interface/AddOns/Blizzard_APIDocumentationGenerated/EditModeManagerConstantsDocumentation.lua).

Only the visibility and enabled state of the settings are refreshed, use [RefreshSystemSettings](#libeditmoderefreshsystemsettingssystemid-settings-subsystemid-) to also refresh their values.

This replaces the setting's `disabled` field, including a `disabled` function.

***

### LibEditMode:RefreshSystemSettings(_systemID[, settings][, subSystemID]_) ![](https://img.shields.io/badge/function-blue)

Refresh the dialog attached to the system's dialog.

* `systemID`: the ID of a system registered with the Edit Mode. See [`Enum.EditModeSystem`](https://warcraft.wiki.gg/wiki/EDIT_MODE_LAYOUTS_UPDATED).
* `settings`: optional table containing settings already registered with [AddSystemSettings](#libeditmodeaddsystemsettingssystemid-settings-subsystemid-) _(table, number indexed)_
* `subSystemID`: optional ID of a subsystem of a system registered with the Edit Mode. See [`Enum.EditMode...SystemIndices`](https://github.com/Gethe/wow-ui-source/blob/live/Interface/AddOns/Blizzard_APIDocumentationGenerated/EditModeManagerConstantsDocumentation.lua).

If `settings` is provided, the values of those settings are refreshed, along with the visibility and enabled state of all settings. An empty table does nothing.  
If `settings` is omitted, the whole dialog is rebuilt, e.g. after adding more settings with [AddSystemSettings](#libeditmodeaddsystemsettingssystemid-settings-subsystemid-).

***

### LibEditMode:AddSystemSettingsButtons(_systemID, buttons[, subSystemID]_) ![](https://img.shields.io/badge/function-blue)

Register extra buttons for a Blizzard system, it will be displayed in a dialog attached to the system's dialog in the Edit Mode.

* `systemID`: the ID of a system registered with the Edit Mode. See [`Enum.EditModeSystem`](https://warcraft.wiki.gg/wiki/EDIT_MODE_LAYOUTS_UPDATED).
* `buttons`: table containing [ButtonObject](Types#buttonobject) entries _(table, number indexed)_
* `subSystemID`: optional ID of a subsystem of a system registered with the Edit Mode. See [`Enum.EditMode...SystemIndices`](https://github.com/Gethe/wow-ui-source/blob/live/Interface/AddOns/Blizzard_APIDocumentationGenerated/EditModeManagerConstantsDocumentation.lua).

***

### LibEditMode:RegisterCallback(_event, callback_) ![](https://img.shields.io/badge/function-blue)

Register extra callbacks whenever an event within the Edit Mode triggers.

* `event`: event name _(string)_
* `callback`: function that will be triggered with the event _(function)_

Possible events:

* `enter`: triggered when the Edit Mode is entered
* `exit`: triggered when the Edit Mode is exited
* `layout`: triggered when the Edit Mode layout is changed (which also occurs at login)
    * signature:
        * `layoutName`: name of the layout
        * `layoutIndex`: index of the layout
* `create`: triggered when a Edit Mode layout has been created
    * signature:
        * `layoutName`: name of the new layout
        * `layoutIndex`: index of the layout
        * `sourceLayoutName`: name of the layout it was copied from, if it was copied
* `rename`: triggered when a Edit Mode layout has been renamed
    * signature:
        * `oldLayoutName`: name of the layout that got renamed
        * `newLayoutName`: new name of the layout
        * `layoutIndex`: index of the layout
* `delete`: triggered when a Edit Mode layout has been deleted
    * signature:
        * `layoutName`: name of the layout that got deleted

Example:

```lua
LibEditMode:RegisterCallback('rename', function(oldLayoutName, newLayoutName, layoutIndex)
    -- do something
end)
```

***

### LibEditMode:GetActiveLayout() ![](https://img.shields.io/badge/function-blue)

Returns the active Edit Mode layout.

This will not return valid data until after the layout has been loaded from the server.  
Data will be available for the ["layout" callback](#libeditmoderegistercallbackevent-callback-).

***

### LibEditMode:GetActiveLayoutName() ![](https://img.shields.io/badge/function-blue)

Returns the active Edit Mode layout name.

This will not return valid data until after the layout has been loaded from the server.  
Data will be available for the ["layout" callback](#libeditmoderegistercallbackevent-callback-).

***

### LibEditMode:IsInEditMode() ![](https://img.shields.io/badge/function-blue)

Returns whether the Edit Mode is currently active.

***

### LibEditMode:GetFrameDefaultPosition(_frame_) ![](https://img.shields.io/badge/function-blue)

Returns the default position table registered with the frame.

* `frame`: registered frame to return positions for

Returns:

* `defaultPosition`: table registered with the frame in [AddFrame](#libeditmodeaddframeframe-callback-default-name-) _(table)_
