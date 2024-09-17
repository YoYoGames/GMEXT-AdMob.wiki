<a id="top"></a>

# **App Open Ads**

This module contains functions for App Open Ads.

App open ads are a special ad format intended for publishers wishing to monetize their app load screens. App open ads can be closed at any time, and are designed to be shown when your users bring your app to the foreground.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [~~AdMob_AppOpenAd_Init~~ :no_entry:](app_open#admob_appopenad_init)
* [AdMob_AppOpenAd_Set_AdUnit](app_open#admob_appopenad_set_adunit)
* [AdMob_AppOpenAd_Enable](app_open#admob_appopenad_enable)
* [AdMob_AppOpenAd_Disable](app_open#admob_appopenad_disable)
* [AdMob_AppOpenAd_IsEnabled](app_open#admob_appopenad_isenabled)
* [AdMob_AppOpenAd_Load](app_open#admob_appopenad_load)
* [AdMob_AppOpenAd_Show](app_open#admob_appopenad_show)
* [AdMob_AppOpenAd_IsLoaded](app_open#admob_appopenad_isloaded)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_AppOpenAd_Init

> :no_entry: This function was **deprecated** with version 1.3.0.

This function initialises the target identifier for app open ads functions.

> [!NOTE]
>
>  Please refer to [AdMob_AppOpenAd_Set_AdUnit](app_open#admob_appopenad_set_adunit) for more information.

<br>

**Syntax:**

> ```gml
> AdMob_AppOpenAd_Init(adUnitId)
> ```

|Argument|Type|Description|
|----|----|----|
|adUnitId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the ad unit|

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

# AdMob_AppOpenAd_Set_AdUnit

This function sets the target identifier for app open ads functions. App open ad functions don't allow multiple pre-loaded identifiers.

<br>

**Syntax:**

> ```gml
> AdMob_AppOpenAd_Set_AdUnit(adUnitId)
> ```

|Argument|Type|Description|
|----|----|----|
|adUnitId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the ad unit|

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

# AdMob_AppOpenAd_Enable

This function enables show App Open Ads when the game resumes from background.

> [!NOTE]
>
>  This is part of the automatic management of the App Open Ad lifecycle, if you with to manually handle it you can turn it of and use the functions [AdMob_AppOpenAd_Load](app_open#admob_appopenad_load) and [AdMob_AppOpenAd_Show](app_open#admob_appopenad_show).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_AppOpenAd_Enable(orientation)
> ```

|Argument|Type|Description|
|----|----|----|
|orientation|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|[DEPRECATED] Required but not used.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_AppOpenAd_OnDismissed"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisement|

<br>

This event is triggered if the awaited task fails.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_AppOpenAd_OnShowFailed"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisement|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error code responsible for the failure|
|errorCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

<br>

This event is triggered if the awaited task succeeds.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_AppOpenAd_OnFullyShown"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisement|

<br>

**Versioning:**

* `1.3.0` - This function was **introduced**.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_AppOpenAd_Disable

This function disables showing of App Open Ads when the game resumes.

> [!NOTE]
>
>  This is part of the automatic management of the App Open Ad lifecycle, if you with to manually handle it you can turn it of and use the functions [AdMob_AppOpenAd_Load](app_open#admob_appopenad_load) and [AdMob_AppOpenAd_Show](app_open#admob_appopenad_show).

<br>

**Syntax:**

> ```gml
> AdMob_AppOpenAd_Disable()
> ```

<br>

 <br>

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

This function returns `true` if the automatic management of the App Open Ad lifecycle is enabled, `false` otherwise.

<br>

**Syntax:**

> ```gml
> AdMob_AppOpenAd_IsEnabled()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Versioning:**

* `1.4.0` - This function was **introduced**.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_AppOpenAd_Load

This function should be called when you want to load an app open ad. Calling it will send a request to the ad server to provide an app open ad, which will then be loaded into the app for display.

This function does not show the ad, just stores it in memory ready to be shown. If you do not call this function before trying to show an ad, nothing will be shown.

> [!NOTE]
>
>  You can check whether the app open ad is loaded or not using the function [AdMob_AppOpenAd_IsLoaded](app_open#admob_appopenad_isloaded).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_AppOpenAd_Load()
> ```

<br>

 <br>

<br>

**Returns:**

> [AdMobErrors](constants#admoberrors)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

This event is triggered if the awaited task succeeds.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_AppOpenAd_OnLoaded"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisement|

<br>

This event is triggered if the awaited task fails.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_AppOpenAd_OnLoadFailed"`|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unit identifier of the advertisement|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error code responsible for the failure|
|errorCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

<br>

**Versioning:**

* `1.4.0` - This function was **introduced**.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_AppOpenAd_Show

This function will show the app open ad, if one is available and loaded. You can check whether an ad is available using the function [AdMob_AppOpenAd_IsLoaded](app_open#admob_appopenad_isloaded).

> [!NOTE]
>
>  While an app open ad is being shown, your app will be put into the background and will effectively be "paused".

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_AppOpenAd_Show()
> ```

<br>

 <br>

<br>

**Returns:**

> [AdMobErrors](constants#admoberrors)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

This event is triggered is the ad view is closed by the user.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_AppOpenAd_OnDismissed"`|

<br>

This event is triggered if the awaited task fails.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_AppOpenAd_OnShowFailed"`|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error code responsible for the failure|
|errorCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

<br>

This event is triggered if the awaited task succeeds.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_AppOpenAd_OnFullyShown"`|

<br>

**Versioning:**

* `1.4.0` - This function was **introduced**.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_AppOpenAd_IsLoaded

This function returns whether an app open ad is loaded.

<br>

**Syntax:**

> ```gml
> AdMob_AppOpenAd_IsLoaded()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Versioning:**

* `1.4.0` - This function was **introduced**.

<br>

<br>