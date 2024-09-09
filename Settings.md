<a id="top"></a>

# **Settings**

This module contains functions related to AdMob settings.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [AdMob_Settings_SetVolume](settings#admob_settings_setvolume)
* [AdMob_Settings_SetMuted](settings#admob_settings_setmuted)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Settings_SetVolume

This method provides control over the sound's loudness when playing rewarded video ads. This method will trigger a reload of the current Interstitial and RewardedVideo ads.

<br>

**Syntax:**

> ```gml
> AdMob_Settings_SetVolume(value)
> ```

|Argument|Type|Description|
|----|----|----|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The amount to set the volume to (a value from 0 (muted) to 1.0 (full media volume). Defaults to 1.0)|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Settings_SetMuted

This method provides control over muting the sound when playing rewarded video ads. This method will trigger a reload of the current Interstitial and RewardedVideo ads.

<br>

**Syntax:**

> ```gml
> AdMob_Settings_SetMuted(value)
> ```

|Argument|Type|Description|
|----|----|----|
|value|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to mute the sound|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>