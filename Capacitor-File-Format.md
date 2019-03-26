A capacitor file contains the following variables:
* **id [string, required]** - The id for this capacitor. Must be unique from other capacitors, otherwise it will throw an error.
* **display_name [string, default: "test"]** - The display name of this capacitor.
* **description [string, default: null]** - A description that will show up in the item's tooltip. Optional.
* **capacity [int, default: 10000]** - The maximum amount of energy the capacitor can hold.
* **max_input_rate [int, default: 100]** - How fast can the capacitor take energy into itself?
* **max_output_rate [int, default: 100]** - How fast can the capacitor output energy?
* **base_color [string, default: "FFFFFF"]** - The base color for the capacitor. Uses regular hex color format.
* **trim_color [string, default: "FFFFFF"]** - The trim color for the capacitor. Also uses regular hex color format.
* **storage_loss_type [string, default: "none"]** - If set to anything other than `none`, makes it so that energy stored will passively drain. This value can either be `none`, `constant`, `percentage`, or `percentage_inverted`.
  * `none` - Capacitor does not lose power passively.
  * `constant` - Capacitor loses a certain amount of power every x ticks as defined in `storage_loss_data`.
  * `percentage` - Capacitor loses a percentage of its stored power every x ticks as defined in `storage_loss_data`.
  * `percentage_inverted` - Capacitor will lose power relative to the amount of empty space left in the capacitor.
* **storage_loss_data [object]** - The data on how the capacitor will lose power. None of these variables do anything if `storage_loss_type` is set to `none`.
  * **loss_value [float, default: 0]** - How much power the capacitor will lose on its loss tick. What it does depends on the loss type:
    * `constant` - This number should be a whole number - defines how much power is lost on its loss tick.
    * `percentage` or `percentage_inverted` - This number should be a decimal between 0 and 1 - defines the percentage of power that is lost on its loss tick.
  * **loss_delay [int, default: 1]** - How frequently the capacitor will drain power. The capacitor will lose power every `loss_delay` ticks.
  * **min_threshold [int, default: 0]** - If the stored power goes lower than this value, the capacitor will stop draining power. Setting this to 0 means that the capacitor will always drain power, and setting this to -1 has the same effect.
  * **max_threshold [int, default: -1]** - If the stored power goes above this value, the capacitor will stop draining power. If set to -1, the capacitor has no max threshold.
* **input_loss_type [string, default: "none"]** - If set to anything other than `none`, the capacitor will lose some power that is input into it. This value can either be `none`, `constant`, `percentage`, or `percentage_inverted`.
  * `none` - Capacitor does not lose any input power.
  * `constant` - Capacitor loses a certain amount of power that is input into it. Note that the power loss is subtracted before being compared against max input rate - for example, if a cable with 10000 FE/t output is trying to a capacitor with 5000 FE max input rate and the capacitor has 2500 FE constant input loss, the capacitor will still gain 5000 FE/t, as 10000 minus the 2500 loss is still larger than the max input rate.
  * `percentage` - Capacitor loses a percentage of power that is input into it.
  * `percentage_inverted` - Capacitor loses power based on the amount being input compared to the maximum input rate as defined in `max_input_rate`.
* **input_loss_value [float, default: 0]** - The amount of input power lost. Different based on `input_loss_type`.
  * `none` - This value does nothing.
  * `constant` - Must be a whole number - the amount of power that is lost on input.
  * `percentage` or `percentage_inverted` - Must be a decimal between 0 and 1 - the percentage of power that is lost on input.
* **retain_energy [boolean, default: false]** - Whether the capacitor will retain power when broken.