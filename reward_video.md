<a id="top"></a>

# **Rewarded Video**

This module contains functions for rewarded video ads.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [~~AdMob_RewardedVideo_Init~~ :no_entry:](reward_video#admob_rewardedvideo_init)
* [AdMob_RewardedVideo_Set_AdUnit](reward_video#admob_rewardedvideo_set_adunit)
* [AdMob_RewardedVideo_Free_Load_Instances](reward_video#admob_rewardedvideo_free_load_instances)
* [AdMob_RewardedVideo_Max_Instances](reward_video#admob_rewardedvideo_max_instances)
* [AdMob_RewardedVideo_Load](reward_video#admob_rewardedvideo_load)
* [AdMob_RewardedVideo_Show](reward_video#admob_rewardedvideo_show)
* [AdMob_RewardedVideo_IsLoaded](reward_video#admob_rewardedvideo_isloaded)
* [AdMob_RewardedVideo_Instances_Count](reward_video#admob_rewardedvideo_instances_count)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_RewardedVideo_Init

> :no_entry: This function was **deprecated** with version 1.3.0.

This function initialises the target identifier for rewarded video ad functions.

> [!NOTE]
>
>  Please refer to [AdMob_RewardedVideo_Set_AdUnit](reward_video#admob_rewardedvideo_set_adunit) for more information.

<br>

**Syntax:**

> ```gml
> AdMob_RewardedVideo_Init(adUnitId)
> ```

|Argument|Type|Description|
|----|----|----|
|adUnitId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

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

# AdMob_RewardedVideo_Set_AdUnit

This function sets the target identifier for rewarded video functions. Rewarded video functions allow multiple identifiers.

<br>

**Syntax:**

> ```gml
> AdMob_RewardedVideo_Set_AdUnit(adUnitId)
> ```

|Argument|Type|Description|
|----|----|----|
|adUnitId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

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

# AdMob_RewardedVideo_Free_Load_Instances

This function releases the requested number of Rewarded Video load instances.

<br>

**Syntax:**

> ```gml
> AdMob_RewardedVideo_Free_Load_Instances(count)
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

# AdMob_RewardedVideo_Max_Instances

This function sets the max number of Rewarded Video load instances, this allows you to present consecutive ads. Default value is 1.

<br>

**Syntax:**

> ```gml
> AdMob_RewardedVideo_Max_Instances(count)
> ```

|Argument|Type|Description|
|----|----|----|
|count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of instances|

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

# AdMob_RewardedVideo_Load

This function should be called when you want to load a rewarded video ad. Calling it will send a request to the ad server to provide a rewarded ad, which will then be loaded into the app for display.

This function does not show the ad, just stores it in memory ready for showing. If you do not call this function before trying to show an ad, nothing will be shown.

> [!NOTE]
>
>  You can check whether a rewarded video is loaded or not using the function [AdMob_RewardedVideo_IsLoaded](reward_video#admob_rewardedvideo_isloaded).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_RewardedVideo_Load()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_RewardedVideo_OnLoadFailed"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisement|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error code responsible for the failure|
|errorCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

<br>

This event is triggered if the awaited task succeeds.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_RewardedVideo_OnLoaded"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisement|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_RewardedVideo_Show

This function will show the next rewarded video ad, if one is available and loaded. You can check whether an ad has previously been loaded using the function [AdMob_RewardedVideo_IsLoaded](reward_video#admob_rewardedvideo_isloaded).

> [!NOTE]
>
>  While a rewarded video ad is being shown, your app will be put into the background and will effectively be "paused".

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_RewardedVideo_Show()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_RewardedVideo_OnDismissed"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisement|

<br>

This event is triggered if the awaited task fails.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_RewardedVideo_OnShowFailed"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisement|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error code responsible for the failure|
|errorCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

<br>

This event is triggered if the awaited task succeeds.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_RewardedVideo_OnFullyShown"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisement|

<br>

This event is triggered if the user should be rewarded.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_RewardedVideo_OnReward"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisement|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_RewardedVideo_IsLoaded

This function returns whether a rewarded video ad has been loaded or not.

<br>

**Syntax:**

> ```gml
> AdMob_RewardedVideo_IsLoaded()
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

# AdMob_RewardedVideo_Instances_Count

This function returns the number of Rewarded video load instances that are ready.

<br>

**Syntax:**

> ```gml
> AdMob_RewardedVideo_Instances_Count()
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