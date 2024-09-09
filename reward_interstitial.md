<a id="top"></a>

# **Rewarded Interstitial**

This module contains functions for rewarded interstitial ads.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [~~AdMob_RewardedInterstitial_Init~~ :no_entry:](reward_interstitial#admob_rewardedinterstitial_init)
* [AdMob_RewardedInterstitial_Set_AdUnit](reward_interstitial#admob_rewardedinterstitial_set_adunit)
* [AdMob_RewardedInterstitial_Free_Load_Instances](reward_interstitial#admob_rewardedinterstitial_free_load_instances)
* [AdMob_RewardedInterstitial_Max_Instances](reward_interstitial#admob_rewardedinterstitial_max_instances)
* [AdMob_RewardedInterstitial_Load](reward_interstitial#admob_rewardedinterstitial_load)
* [AdMob_RewardedInterstitial_Show](reward_interstitial#admob_rewardedinterstitial_show)
* [AdMob_RewardedInterstitial_IsLoaded](reward_interstitial#admob_rewardedinterstitial_isloaded)
* [AdMob_RewardedInterstitial_Instances_Count](reward_interstitial#admob_rewardedinterstitial_instances_count)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_RewardedInterstitial_Init

> :no_entry: This function was **deprecated** with version 1.3.0.

This function initialises the target identifier for rewarded interstitial ad functions.

> [!NOTE]
>
>  Please refer to [AdMob_RewardedInterstitial_Set_AdUnit](reward_interstitial#admob_rewardedinterstitial_set_adunit) for more information.

<br>

**Syntax:**

> ```gml
> AdMob_RewardedInterstitial_Init(adUnitId)
> ```

|Argument|Type|Description|
|----|----|----|
|adUnitId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ad unit ID|

<br>

 <br>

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

# AdMob_RewardedInterstitial_Set_AdUnit

This function sets the target identifier for rewarded interstitial functions. Rewarded interstitial functions allow multiple identifiers.

<br>

**Syntax:**

> ```gml
> AdMob_RewardedInterstitial_Set_AdUnit(adUnitId)
> ```

|Argument|Type|Description|
|----|----|----|
|adUnitId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ad unit ID|

<br>

 <br>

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

# AdMob_RewardedInterstitial_Free_Load_Instances

This function releases the requested number of Rewarded Interstitial load instances.

<br>

**Syntax:**

> ```gml
> AdMob_RewardedInterstitial_Free_Load_Instances(count)
> ```

|Argument|Type|Description|
|----|----|----|
|count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of instances to release (-1 will free all the loaded instances)|

<br>

 <br>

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

# AdMob_RewardedInterstitial_Max_Instances

This function sets the maximum number of Rewarded Insterstitials load instances, this allows you to present consecutive ads. Default value is 1.

<br>

**Syntax:**

> ```gml
> AdMob_RewardedInterstitial_Max_Instances(count)
> ```

|Argument|Type|Description|
|----|----|----|
|count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

 <br>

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

# AdMob_RewardedInterstitial_Load

This function should be called when you want to load a rewarded interstitial ad. Calling it will send a request to the ad server to provide a rewarded ad, which will then be loaded into the app for display.

This function does not show the ad, just stores it in memory ready for showing. If you do not call this function before trying to show an ad, nothing will be shown.

> [!NOTE]
>
>  You can check whether a rewarded interstitial is loaded or not using the function [AdMob_RewardedInterstitial_IsLoaded](reward_interstitial#admob_rewardedinterstitial_isloaded).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_RewardedInterstitial_Load()
> ```

<br>

 <br>

<br>

**Returns:**

> [AdMobErrors](constants#admoberrors)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

This event is triggered if the awaited task fails.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_RewardedInterstitial_OnLoadFailed"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisement|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error code responsible for the failure|
|errorCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

<br>

This event is triggered if the awaited task succeeds.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_RewardedInterstitial_OnLoaded"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisement|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_RewardedInterstitial_Show

This function will show the next rewarded video ad, if one is available and loaded. You can check whether an ad has previously been loaded using the function [AdMob_RewardedInterstitial_IsLoaded](reward_interstitial#admob_rewardedinterstitial_isloaded).

> [!NOTE]
>
>  While a rewarded interstitial ad is being shown, your app will be put into the background and will effectively be "paused".

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_RewardedInterstitial_Show()
> ```

<br>

 <br>

<br>

**Returns:**

> [AdMobErrors](constants#admoberrors)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

This event is triggered when the ad view is closed by the user.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_RewardedInterstitial_OnDismissed"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisement|

<br>

This event is triggered if the awaited task fails.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_RewardedInterstitial_OnShowFailed"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisement|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error code responsible for the failure|
|errorCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

<br>

This event is triggered if the awaited task succeeds.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_RewardedInterstitial_OnFullyShown"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisement|

<br>

This event is triggered if the user should be rewarded.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_RewardedInterstitial_OnReward"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisement|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_RewardedInterstitial_IsLoaded

This function returns whether a rewarded interstitial ad has been loaded or not.

<br>

**Syntax:**

> ```gml
> AdMob_RewardedInterstitial_IsLoaded()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_RewardedInterstitial_Instances_Count

This function returns the number of Rewarded Interstitial load instances that are ready.

<br>

**Syntax:**

> ```gml
> AdMob_RewardedInterstitial_Instances_Count()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Versioning:**

* `1.3.0` - This function was **introduced**.

<br>

<br>