<a id="top"></a>

# **Rewarded Video**

Functions for loading and showing rewarded video ads - full-screen ads that grant the player
an in-game reward for watching to completion.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [admob_rewarded_video_set_ad_unit](reward_video#admob_rewarded_video_set_ad_unit)
* [admob_rewarded_video_load](reward_video#admob_rewarded_video_load)
* [admob_rewarded_video_is_valid](reward_video#admob_rewarded_video_is_valid)
* [admob_rewarded_video_dispose](reward_video#admob_rewarded_video_dispose)
* [admob_rewarded_video_show](reward_video#admob_rewarded_video_show)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [AdMobRewardedVideoShowEvent](reward_video#admobrewardedvideoshowevent)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_rewarded_video_set_ad_unit

Sets the default ad unit ID used by [admob_rewarded_video_load](reward_video#admob_rewarded_video_load) when its own
`ad_unit_id` argument is omitted.

<br>

**Syntax:**

> ```gml
> admob_rewarded_video_set_ad_unit(ad_unit_id)
> ```

|Argument|Type|Description|
|----|----|----|
|ad_unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The rewarded video ad unit ID, from the AdMob dashboard.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_rewarded_video_load

Loads a rewarded video ad. Multiple rewarded videos can be in flight at once - each
successful load produces its own independent `handle`, so you can pre-load several and show them
later in any order.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> admob_rewarded_video_load(callback, ad_unit_id=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the load completes or fails.|
|ad_unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ad unit ID to load. If omitted, uses the unit set by<br>[admob_rewarded_video_set_ad_unit](reward_video#admob_rewarded_video_set_ad_unit).|

<br>

**Returns:**

> [AdMobError](general#admoberror)

[AdMobError](general#admoberror).Ok if the load request was accepted, an error
code otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the load completes or fails.

|Key|Type|Description|
|----|----|----|
|result|[AdMobResult](general#admobresult)|The load outcome.|
|handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle identifying this loaded ad instance, for use with<br>[admob_rewarded_video_show](reward_video#admob_rewarded_video_show)/[admob_rewarded_video_is_valid](reward_video#admob_rewarded_video_is_valid)/<br>[admob_rewarded_video_dispose](reward_video#admob_rewarded_video_dispose). Only present on success.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_rewarded_video_is_valid

Checks whether a handle still refers to a loaded, unshown rewarded video ad instance.

<br>

**Syntax:**

> ```gml
> admob_rewarded_video_is_valid(handle)
> ```

|Argument|Type|Description|
|----|----|----|
|handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle returned by [admob_rewarded_video_load](reward_video#admob_rewarded_video_load).|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if the handle is still valid (loaded, not yet shown or disposed).

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_rewarded_video_dispose

Releases a loaded rewarded video ad instance without showing it. Does nothing if the handle
is already invalid.

<br>

**Syntax:**

> ```gml
> admob_rewarded_video_dispose(handle)
> ```

|Argument|Type|Description|
|----|----|----|
|handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle returned by [admob_rewarded_video_load](reward_video#admob_rewarded_video_load).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_rewarded_video_show

Shows a loaded rewarded video ad full-screen. `handle` is consumed by this call (whether it
succeeds or fails) - it cannot be shown again, even if `admob_rewarded_video_show` itself fails.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> admob_rewarded_video_show(handle, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle returned by [admob_rewarded_video_load](reward_video#admob_rewarded_video_load).|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call for the ad's show-lifecycle events.|

<br>

**Returns:**

> [AdMobError](general#admoberror)

[AdMobError](general#admoberror).Ok if the show request was accepted,
[AdMobError](general#admoberror).InvalidHandle if `handle` is invalid, already shown, or already disposed, an
error code otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once per show-lifecycle event on success; fires once with `success = false` and no
`type` if the ad fails to show.

|Key|Type|Description|
|----|----|----|
|result|[AdMobResult](general#admobresult)|The event's result.|
|type|[AdMobRewardedVideoShowEvent](reward_video#admobrewardedvideoshowevent)|Which show-lifecycle event this is. Absent when<br>`result.success` is `false`.|
|reward|[AdMobReward](general#admobreward)|The reward the user earned. Only present when `type` is<br>[AdMobRewardedVideoShowEvent](reward_video#admobrewardedvideoshowevent).Reward.|

<br>

**Example:**

```gml
admob_rewarded_video_show(global.rewarded_handle, function(_result, _type = undefined, _reward = undefined)
{
    if (_type == AdMobRewardedVideoShowEvent.Reward)
        show_debug_message($"Earned {_reward.amount} {_reward.type}");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobRewardedVideoShowEvent

The show-lifecycle events [admob_rewarded_video_show](reward_video#admob_rewarded_video_show)'s callback can fire with on
success. Numeric values are extension-owned.

These constants are referenced by the following functions:

* [admob_rewarded_video_show](reward_video#admob_rewarded_video_show)

<br>

|Member|Description|
|----|----|
|`Shown`|The rewarded video was displayed.|
|`Dismissed`|The user closed the rewarded video.|
|`Clicked`|The user clicked the rewarded video.|
|`Impression`|The rewarded video recorded an impression.|
|`Reward`|The user earned a reward - the callback's `reward` argument is present for this<br>event only.|

<br>


---
