<a id="top"></a>

# **General**

This module contains general functions for working with AdMob.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [AdMob_Initialize](general#admob_initialize)
* [AdMob_SetTestDeviceId](general#admob_settestdeviceid)
* [AdMob_Events_OnPaidEvent](general#admob_events_onpaidevent)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Initialize

This function initialises the Google AdMob API and should be called at the start of your game.

<br>

**Syntax:**

> ```gml
> AdMob_Initialize()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_SetTestDeviceId

This function tells the app to use test ads instead of "live" ads, essential for testing whether your ads work without generating potentially fraudulent click-throughs.

> [!NOTE]
>
>  This function should be called BEFORE calling [AdMob_Initialize](general#admob_initialize).

<br>

**Syntax:**

> ```gml
> AdMob_SetTestDeviceId()
> ```

<br>

 <br>

<br>

**Returns:**

> [AdMobErrors](constants#admoberrors)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Events_OnPaidEvent

This function enables the paid load callbacks.

> [!NOTE]
>
>  You should enable this feature in your console too https://support.google.com/admob/answer/11322405.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_Events_OnPaidEvent(enable)
> ```

|Argument|Type|Description|
|----|----|----|
|enable|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to enable paid load callbacks.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"AdMob_OnPaidEvent"`|
|mediation_adapter_class_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The mediation adapter class name of the ad network that loaded the ad.|
|unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|identifier of the ad|
|ad_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`'Banner"`, `"Interstitial"`, `"Rewarded"`, `"RewardedInterstitial"` or `"AppOpen"`|
|micros|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ad's value in micro-units, where 1,000,000 micro-units equal one unit of the currency.|
|currency_code|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value's ISO 4217 currency code.|
|precision|[AdMobAdValuePrecision](constants#admobadvalueprecision)|The precision type of the reported ad value.|
|ad_source_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Gets the ad source representing the specific ad network that serves the impression. For campaigns, Mediated House Ads is returned for a mediated ads campaign goal type, and Reservation Campaign is returned for impression and click goal types. See Ad sources for the list of possible ad source names when an ad network serves the ad.|
|ad_source_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Gets the ad source ID associated with this adapter response. For campaigns, 6060308706800320801 is returned for a mediated ads campaign goal type, and 7068401028668408324 is returned for impression and click goal types. See Ad sources for the list of possible ad source IDs when an ad network serves the ad.|
|ad_source_instance_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Gets the ad source instance name associated with this adapter response.|
|ad_source_instance_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Gets the ad source instance ID associated with this adapter response.|

<br>

<br>