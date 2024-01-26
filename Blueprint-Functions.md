![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/All_BP.png)


The only blueprint exposed functions are as follows

# Update Resolution
![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Update_Resolution.png)
* X - Integer
* Y - Integer

Updates the resolution used for the Distance Field render targets

***

# Refresh Resolution
![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Refresh_Resolution.png)

Updates the resolution used for the Distance Field render targets using the current viewport resolution

***

# Is Automatic Resize Enabled
![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Is_Automatic_Resize_Enabled.png)
* Returns - Boolean

Returns whether or not [Automatic Resize](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Plugin-Settings#automatic-resize) is enabled or not

***

# Set Automatic Resize Enabled
![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Set_Automatic_Resize.png)
* Enabled - Boolean

Sets the enabled state of the [Automatic Resize](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Plugin-Settings#automatic-resize) setting.

***

# Is Distance Field Outline Enabled
![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Is_Setting_Enabled_BP.png)
* Index - Integer
* Returns - Boolean

The index points to the settings of the same index in the settings set in Project Settings.
Returns true if the appropriate Distance Field Outline settings are enabled.

***
# Set Distance Field Outline Enabled
![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Toggle_Setting_Enabled_BP.png)
* Index - Integer
* Enabled - Boolean

Sets the Distance Field setting at the given index to the provided enabled state

***

# Has Enabled Process Masks
![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Has_Enabled_Process_Masks.png)
* Returns - Boolean

Returns true if any of the Distance Field settings is using a [process mask](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Plugin-Settings#automatic-resize).

***

# Has Enabled Process Mask
![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Has_Enabled_Process_Mask.png)
* Index - Integer
* Returns - Boolean

Returns true if the setting at the specified index is using a process mask.

***

# Set Process mask
![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Set_Process_Mask.png)
* Index - Integer
* Mask Size - EProcessMaskSize

Sets the process mask value on the setting at the specified index.