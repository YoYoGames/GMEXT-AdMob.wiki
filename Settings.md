<a id="top"></a>

# **Settings**

App-wide audio settings for video ads.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [admob_settings_set_volume](settings#admob_settings_set_volume)
* [admob_settings_set_muted](settings#admob_settings_set_muted)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_settings_set_volume

Sets the app-level volume for video ads (rewarded video, and any video content in
interstitial/rewarded interstitial/app open/banner ads). Applies to ads loaded after this call.

<br>

**Syntax:**

> ```gml
> admob_settings_set_volume(value)
> ```

|Argument|Type|Description|
|----|----|----|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The volume, from `0` (silent) to `1` (full volume).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_settings_set_muted

Sets the app-level mute state for video ads. Applies to ads loaded after this call.

<br>

**Syntax:**

> ```gml
> admob_settings_set_muted(muted)
> ```

|Argument|Type|Description|
|----|----|----|
|muted|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` to mute video ads.|

<br>

**Returns:**

> N/A

<br>


---
