<a id="top"></a>

# **Interstitial**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [~~AdMob_Interstitial_Init~~ :no_entry:](interstitial#admob_interstitial_init)
* [AdMob_Interstitial_Set_AdUnit](interstitial#admob_interstitial_set_adunit)
* [Admob_Interstitial_Free_Load_Instances](interstitial#admob_interstitial_free_load_instances)
* [Admob_Interstitial_Max_Instances](interstitial#admob_interstitial_max_instances)
* [AdMob_Interstitial_Load](interstitial#admob_interstitial_load)
* [AdMob_Interstitial_Show](interstitial#admob_interstitial_show)
* [AdMob_Interstitial_IsLoaded](interstitial#admob_interstitial_isloaded)
* [AdMob_Interstitial_Instances_Count](interstitial#admob_interstitial_instances_count)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Interstitial_Init

> :no_entry: This function was **deprecated** with version 1.3.0.

Initializes the target identifier for interstitial ad functions.
> [!NOTE]
> Please refer to [AdMob_Interstitial_Set_AdUnit](interstitial#admob_interstitial_set_adunit) for more information.

<br>

**Syntax:**

> ```gml
> AdMob_Interstitial_Init(adUnitId)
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

# AdMob_Interstitial_Set_AdUnit

Set the target identifier for interstitial functions, Interstitials functions allow multiple identifiers

<br>

**Syntax:**

> ```gml
> AdMob_Interstitial_Set_AdUnit(adUnitId)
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

# Admob_Interstitial_Free_Load_Instances

Release Interstitial load instances (passing -1 will free all the loaded instances).

<br>

**Syntax:**

> ```gml
> Admob_Interstitial_Free_Load_Instances(count)
> ```

|Argument|Type|Description|
|----|----|----|
|count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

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

# Admob_Interstitial_Max_Instances

Set the max number of Interstitial load instances, this allow present consecutiva ads. Default value is 1.

<br>

**Syntax:**

> ```gml
> Admob_Interstitial_Max_Instances(count)
> ```

|Argument|Type|Description|
|----|----|----|
|count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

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

# AdMob_Interstitial_Load

This function should be called when you want to load an interstitial ad. Calling it will send a request to the ad server to provide an interstitial ad, which will then be loaded into the app for display. This function does not show the ad, just stores it in memory ready for being shown. If you do not call this function before trying to show an ad, nothing will be shown. Note that you can check whether an interstitial is loaded or not using the function AdMob_Interstitial_IsLoaded.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_Interstitial_Load()
> ```

<br>

**Returns:**

> [AdMobErrors](constants#admoberrors)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

This event is triggered is the awaited task succeeds.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_Interstitial_OnLoaded"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisment|

<br>

This event is triggered is the awaited task fails.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_Interstitial_OnLoadFailed"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisment|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error code responsible for the failure|
|errorCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Interstitial_Show

This function will show the interstitial ad, if one is available and loaded. You can check whether an ad is available using the function AdMob_Interstitial_IsLoaded. Note that while an interstitial is being shown, your app will be put into the background and will effectively be “paused”.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_Interstitial_Show()
> ```

<br>

**Returns:**

> [AdMobErrors](constants#admoberrors)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

This event is triggered is the ad view is closed by the user.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_Interstitial_OnDismissed"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisment|

<br>

This event is triggered is the awaited task fails.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_Interstitial_OnShowFailed"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisment|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error code responsible for the failure|
|errorCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

<br>

This event is triggered is the awaited task succeeds.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_Interstitial_OnFullyShown"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisment|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Interstitial_IsLoaded

This function will return whether or not the interstitial ad is loaded.

<br>

**Syntax:**

> ```gml
> AdMob_Interstitial_IsLoaded()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Interstitial_Instances_Count

Return the number of Interstitial load instances are ready.

<br>

**Syntax:**

> ```gml
> AdMob_Interstitial_Instances_Count()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Versioning:**

* `1.3.0` - This function was **introduced**.

<br>

<br>