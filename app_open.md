<a id="top"></a>

# **App Open**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [~~AdMob_AppOpenAd_Init~~ :no_entry:](app_open#admob_appopenad_init)
* [AdMob_AppOpenAd_Set_AdUnit](app_open#admob_appopenad_set_adunit)
* [AdMob_AppOpenAd_Enable](app_open#admob_appopenad_enable)
* [AdMob_AppOpenAd_Disable](app_open#admob_appopenad_disable)
* [AdMob_AppOpenAd_IsEnabled](app_open#admob_appopenad_isenabled)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_AppOpenAd_Init

> :no_entry: This function was **deprecated** with version 1.3.0.

Initializes the target identifier for app open ads functions.
> [!NOTE]
> Please refer to [AdMob_AppOpenAd_Set_AdUnit](app_open#admob_appopenad_set_adunit) for more information.

<br>

**Syntax:**

> ```gml
> AdMob_AppOpenAd_Init(adUnitId)
> ```

|Argument|Type|Description|
|----|----|----|
|adUnitId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> N/A

<br>

**Versioning:**

* `1.3.0` - :no_entry: This function was **deprecated**.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_AppOpenAd_Set_AdUnit

Set the target identifier for app open ads functions, app open ads funcitons doesn't allow multiple pre-loaded identifiers.

<br>

**Syntax:**

> ```gml
> AdMob_AppOpenAd_Set_AdUnit(adUnitId)
> ```

|Argument|Type|Description|
|----|----|----|
|adUnitId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> N/A

<br>

**Versioning:**

* `1.3.0` - This function was **introduced**.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_AppOpenAd_Enable

Enable show App Open Ads when game resumes from background.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_AppOpenAd_Enable(orientation)
> ```

|Argument|Type|Description|
|----|----|----|
|orientation|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> [AdMobErrors](constants#admoberrors)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

This event is triggered when the ad view is closed by the user.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_AppOpenAd_OnDismissed"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisment|

<br>

This event is triggered is the awaited task fails.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_AppOpenAd_OnShowFailed"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisment|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error code responsible for the failure|
|errorCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

<br>

This event is triggered is the awaited task succeeds.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_AppOpenAd_OnFullyShown"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisment|

<br>

**Versioning:**

* `1.3.0` - This function was **introduced**.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_AppOpenAd_Disable

Disable show App Open Ads when game resume

<br>

**Syntax:**

> ```gml
> AdMob_AppOpenAd_Disable()
> ```

<br>

**Returns:**

> [AdMobErrors](constants#admoberrors)

<br>

**Versioning:**

* `1.3.0` - This function was **introduced**.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_AppOpenAd_IsEnabled

Return the true if app open ads are enabled. Otherwise return false.

<br>

**Syntax:**

> ```gml
> AdMob_AppOpenAd_IsEnabled()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>