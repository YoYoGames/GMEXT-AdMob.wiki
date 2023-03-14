# App Open Ad Functions

## Functions

* [AdMob_AppOpenAd_Init](#admob_appopenad_init-new)
* [AdMob_AppOpenAd_Load](#admob_appopenad_load-new)
* [AdMob_AppOpenAd_IsLoaded](#admob_appopenad_isloaded-new)
* [AdMob_AppOpenAd_Show](#admob_appopenad_show-new)

<br />

---

## AdMob_AppOpenAd_Init [NEW]

This is a required initialization if you want to use application open (resume) ads. Allows you to set up the unique string id for rewarded interstitial ads.

**Syntax:**

```gml
AdMob_AppOpenAdd_Init(ad_id)
```

|Argument|Type|Description|
|---|---|---|
|ad_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique id of the application open ad block.|

**Returns:**

> N/A

<br />

## AdMob_AppOpenAd_Load [NEW]

This function should be called when you want to load an application open ad. Calling it will send a request to the ad server to provide an opening ad, which will then be loaded into the app for display. This function does not show the ad, just stores it in memory ready for showing. If you do not call this function before trying to show an ad, nothing will be shown. Note that you can check whether an application open ad is loaded or not using the function [AdMob_AppOpenAdd_IsLoaded](AdMob_AppOpenAdd_IsLoaded).

**Syntax:**

```gml
AdMob_AppOpenAd_Load(orientation)
```

|Argument|Type|Description|
|---|---|---|
|orientation|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The orientation of the ad to be loaded.|

**Returns:**

> N/A

**Triggers:**

> [Social Async Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

**<if succeeds\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the string "AdMob_AppOpenAd_OnLoaded"|

**<if fails\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string"AdMob_AppOpenAd_OnLoadFailed"|
|errorCode|[int](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error code responsible for the failure|
|errorMessage|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error message of the error code|

<br />

## AdMob_AppOpenAd_IsLoaded [NEW]

This function will return whether the application open ad has been loaded or not.

**Syntax:**

```gml
AdMob_AppOpenAd_IsLoaded()
```

**Returns:**

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) 1 if ad is loaded; 0 if ad is not loaded

<br />

## AdMob_AppOpenAd_Show [NEW]

This function will show the rewarded video ad, if one is available and loaded. You can check whether an ad has previously been loaded  using the function [AdMob_RewardedInterstitial_IsLoaded](AdMob_RewardedInterstitial_IsLoaded). Note that while a rewarded interstitial ad is being shown, your app will be put into the background and will effectively be “paused”.

**Syntax:**

```gml
AdMob_AppOpenAd_Show()
```

**Returns:**

> N/A

**Triggers:**

> Social Async Event

**<if succeeds\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string "AdMob_AppOpenAd_OnFullyShown"|

**<if fails\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string "AdMob_AppOpenAd_OnShowFailed"|
|errorCode|[int](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error code responsible for the failure|
|errorMessage|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

Upon being **dismissed** another event is triggered:

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string "AdMob_AppOpenAd_OnDismissed"|

