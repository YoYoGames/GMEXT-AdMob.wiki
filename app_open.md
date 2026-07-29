<a id="top"></a>

# **App Open Ads**

Functions for app open ads - a special format intended for monetizing your app's loading
screen. App open ads can be closed at any time and are designed to be shown when your users bring
your app to the foreground.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [admob_app_open_ad_set_ad_unit](app_open#admob_app_open_ad_set_ad_unit)
* [admob_app_open_ad_enable](app_open#admob_app_open_ad_enable)
* [admob_app_open_ad_disable](app_open#admob_app_open_ad_disable)
* [admob_app_open_ad_is_enabled](app_open#admob_app_open_ad_is_enabled)
* [admob_app_open_ad_is_loaded](app_open#admob_app_open_ad_is_loaded)
* [admob_app_open_ad_load](app_open#admob_app_open_ad_load)
* [admob_app_open_ad_show](app_open#admob_app_open_ad_show)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [AdMobAppOpenAdShowEvent](app_open#admobappopenadshowevent)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_app_open_ad_set_ad_unit

Sets the ad unit ID used by [admob_app_open_ad_load](app_open#admob_app_open_ad_load)/
[admob_app_open_ad_enable](app_open#admob_app_open_ad_enable).

<br>

**Syntax:**

> ```gml
> admob_app_open_ad_set_ad_unit(ad_unit_id)
> ```

|Argument|Type|Description|
|----|----|----|
|ad_unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The app open ad unit ID, from the AdMob dashboard.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_app_open_ad_enable

Turns on automatic app open ads: every time the app returns to the foreground, this
automatically loads (if needed) and shows an app open ad, using `callback` for both the load
outcome and the show-lifecycle events - unless [admob_app_open_ad_load](app_open#admob_app_open_ad_load)/
[admob_app_open_ad_show](app_open#admob_app_open_ad_show) are called manually with their own callback in the meantime.
This models Google's own `AppOpenAdManager` sample pattern for a cold-start/splash ad. There is
only ever one app open ad instance - no handles, unlike the interstitial/rewarded families.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> admob_app_open_ad_enable(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call for both the automatic load outcome and the<br>automatic show-lifecycle events.|

<br>

**Returns:**

> [AdMobError](general#admoberror)

[AdMobError](general#admoberror).Ok if enabling succeeded, an error code
otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once per automatic load outcome, then once per automatic show-lifecycle event whenever
the app returns to the foreground. Same argument shape as [admob_app_open_ad_load](app_open#admob_app_open_ad_load)'s and
[admob_app_open_ad_show](app_open#admob_app_open_ad_show)'s callbacks respectively.

|Key|Type|Description|
|----|----|----|
|result|[AdMobResult](general#admobresult)|The event's result.|
|type|[AdMobAppOpenAdShowEvent](app_open#admobappopenadshowevent)|Present only for a show-lifecycle event (absent for a<br>load outcome, or when `result.success` is `false`).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_app_open_ad_disable

Turns off automatic app open ads, previously enabled with
[admob_app_open_ad_enable](app_open#admob_app_open_ad_enable). The app no longer auto-loads or auto-shows an app open ad
when returning to the foreground.

<br>

**Syntax:**

> ```gml
> admob_app_open_ad_disable()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_app_open_ad_is_enabled

Checks whether automatic app open ads are currently turned on.

<br>

**Syntax:**

> ```gml
> admob_app_open_ad_is_enabled()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if [admob_app_open_ad_enable](app_open#admob_app_open_ad_enable) was called and
[admob_app_open_ad_disable](app_open#admob_app_open_ad_disable) hasn't been called since.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_app_open_ad_is_loaded

Checks whether an app open ad is currently loaded and ready to show.

<br>

**Syntax:**

> ```gml
> admob_app_open_ad_is_loaded()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if an app open ad is loaded.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_app_open_ad_load

Manually loads an app open ad. There is only ever one app open ad instance - loading again
while one is already loaded is a no-op that immediately reports success.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> admob_app_open_ad_load(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the load completes or fails.|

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

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_app_open_ad_show

Manually shows the currently-loaded app open ad full-screen.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> admob_app_open_ad_show(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call for the ad's show-lifecycle events.|

<br>

**Returns:**

> [AdMobError](general#admoberror)

[AdMobError](general#admoberror).Ok if the show request was accepted,
[AdMobError](general#admoberror).NoAdsLoaded if no app open ad is currently loaded, an error code otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once per show-lifecycle event on success; fires once with `success = false` and no
`type` if the ad fails to show.

|Key|Type|Description|
|----|----|----|
|result|[AdMobResult](general#admobresult)|The event's result.|
|type|[AdMobAppOpenAdShowEvent](app_open#admobappopenadshowevent)|Which show-lifecycle event this is. Absent when<br>`result.success` is `false`.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobAppOpenAdShowEvent

The show-lifecycle events [admob_app_open_ad_show](app_open#admob_app_open_ad_show)'s (and, when auto-showing,
[admob_app_open_ad_enable](app_open#admob_app_open_ad_enable)'s) callback can fire with on success. Numeric values are
extension-owned.

These constants are referenced by the following functions:

* [admob_app_open_ad_enable](app_open#admob_app_open_ad_enable)
* [admob_app_open_ad_show](app_open#admob_app_open_ad_show)

<br>

|Member|Description|
|----|----|
|`Shown`|The app open ad was displayed.|
|`Dismissed`|The user closed the app open ad.|
|`Clicked`|The user clicked the app open ad.|
|`Impression`|The app open ad recorded an impression.|

<br>


---
