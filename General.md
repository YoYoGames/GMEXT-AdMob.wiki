<a id="top"></a>

# **General**

Initialization, the shared paid-event stream, server-side verification, and the shared result
types every other module's callbacks use.

## Functions

Initialization and cross-family functions.

* [admob_initialize](general#admob_initialize)
* [admob_set_test_device_id](general#admob_set_test_device_id)
* [admob_events_on_paid_event](general#admob_events_on_paid_event)
* [admob_server_side_verification_set](general#admob_server_side_verification_set)
* [admob_server_side_verification_clear](general#admob_server_side_verification_clear)

## Structs

Shared data types used across every module.

* [AdMobResult](general#admobresult)
* [AdMobReward](general#admobreward)
* [AdMobPaidEvent](general#admobpaidevent)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [AdMobError](general#admoberror)
* [AdMobAdType](general#admobadtype)
* [AdMobPrecisionType](general#admobprecisiontype)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_initialize

Initializes the Google Mobile Ads SDK. Call this once, before any other AdMob function
(other than [admob_set_test_device_id](general#admob_set_test_device_id), which must be called *before* this one if you
need test ads on the current device). Every other function in this extension fails with
[AdMobError](general#admoberror).NotInitialized until this has completed successfully.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> admob_initialize(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once initialization completes or fails.|

<br>

**Returns:**

> [AdMobError](general#admoberror)

[AdMobError](general#admoberror).Ok if the initialization request was accepted,
an error code if it was rejected outright (e.g. already initialized).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the SDK finishes starting up (or fails to).

|Key|Type|Description|
|----|----|----|
|result|[AdMobResult](general#admobresult)|The initialization outcome.|

<br>

**Example:**

```gml
admob_initialize(function(_result)
{
    if (_result.success)
        show_debug_message("AdMob initialized");
    else
        show_debug_message($"AdMob failed to initialize: {_result.error_message}");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_set_test_device_id

Marks the current device as a test device, so every ad request from this session returns a
Google test ad instead of a live ad. Must be called **before** [admob_initialize](general#admob_initialize) -
calling it after initialization returns [AdMobError](general#admoberror).IllegalCall.
> [!IMPORTANT]
>
>  Never ship a build with this enabled - it must only be used during development.

<br>

**Syntax:**

> ```gml
> admob_set_test_device_id()
> ```

<br>

**Returns:**

> [AdMobError](general#admoberror)

[AdMobError](general#admoberror).Ok on success,
[AdMobError](general#admoberror).IllegalCall if the SDK is already initialized.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_events_on_paid_event

Subscribes to (or unsubscribes from) Google's paid-event stream, shared across every ad
family this extension wraps. Once subscribed, `callback` fires once per ad impression that earns
revenue, for every banner/interstitial/rewarded video/rewarded interstitial/app open ad shown -
check [AdMobPaidEvent](general#admobpaidevent).ad_type to tell which family it came from.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> admob_events_on_paid_event(enabled, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` to subscribe, `false` to unsubscribe (in which case `callback` is<br>ignored and can be `undefined`).|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call for every paid impression.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once per ad impression that earns revenue, across every ad family.

|Key|Type|Description|
|----|----|----|
|event|[AdMobPaidEvent](general#admobpaidevent)|The paid-event details.|

<br>

**Example:**

```gml
admob_events_on_paid_event(true, function(_event)
{
    show_debug_message($"Earned {_event.value_micros / 1000000} {_event.currency_code} from {_event.ad_type}");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_server_side_verification_set

Configures the custom data Google's [Server-Side Verification](https://developers.google.com/admob/android/ssv)
feature attaches to the reward callback your backend receives when a rewarded video or rewarded
interstitial ad is completed. Applies to every rewarded ad loaded after this call.

<br>

**Syntax:**

> ```gml
> admob_server_side_verification_set(user_id, custom_data)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An opaque identifier for the current user, echoed back to your server in<br>the SSV callback.|
|custom_data|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Arbitrary custom data, echoed back to your server in the SSV callback.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_server_side_verification_clear

Clears the server-side-verification data previously set with
[admob_server_side_verification_set](general#admob_server_side_verification_set). Rewarded ads loaded after this call carry no SSV
custom data.

<br>

**Syntax:**

> ```gml
> admob_server_side_verification_clear()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobError

Extension-defined error codes returned synchronously by most functions in this extension.
These are **not** raw Google Mobile Ads SDK error codes - a Google SDK failure is instead reported
asynchronously via [AdMobResult](general#admobresult).sdk_error_code in the relevant callback.

These constants are referenced by the following functions:

* [admob_app_open_ad_enable](app_open#admob_app_open_ad_enable)
* [admob_app_open_ad_load](app_open#admob_app_open_ad_load)
* [admob_app_open_ad_show](app_open#admob_app_open_ad_show)
* [admob_banner_create](banner#admob_banner_create)
* [admob_banner_create_ext](banner#admob_banner_create_ext)
* [admob_consent_request_info_update](consent#admob_consent_request_info_update)
* [admob_consent_load](consent#admob_consent_load)
* [admob_consent_show](consent#admob_consent_show)
* [admob_initialize](general#admob_initialize)
* [admob_set_test_device_id](general#admob_set_test_device_id)
* [admob_interstitial_load](interstitial#admob_interstitial_load)
* [admob_interstitial_show](interstitial#admob_interstitial_show)
* [admob_rewarded_video_load](reward_video#admob_rewarded_video_load)
* [admob_rewarded_video_show](reward_video#admob_rewarded_video_show)
* [admob_rewarded_interstitial_load](reward_interstitial#admob_rewarded_interstitial_load)
* [admob_rewarded_interstitial_show](reward_interstitial#admob_rewarded_interstitial_show)

<br>

|Member|Description|
|----|----|
|`Ok`|The call succeeded.|
|`NotInitialized`|[admob_initialize](general#admob_initialize) has not completed successfully yet.|
|`InvalidAdId`|No ad unit ID has been set for this ad family (or it is empty).|
|`AdLimitReached`|Reserved for future use.|
|`NoAdsLoaded`|The requested ad instance has not been loaded (or has already been shown/disposed).|
|`NoActiveBannerAd`|Reserved for future use.|
|`IllegalCall`|The call is not valid in the SDK's current state (e.g. calling<br>[admob_set_test_device_id](general#admob_set_test_device_id) after [admob_initialize](general#admob_initialize)).|
|`NullViewHandler`|The game's view is not available yet (too early in the app lifecycle).|
|`InvalidHandle`|The handle passed does not refer to a currently-loaded ad instance - it may<br>already have been shown, disposed, or never existed.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobAdType

Distinguishes which ad family a shared [admob_events_on_paid_event](general#admob_events_on_paid_event) callback fired
for. Extension-owned - Google's own `AdValue` type carries no ad-family concept.

These constants are referenced by the following structs:

* [AdMobPaidEvent](general#admobpaidevent)

<br>

|Member|Description|
|----|----|
|`Banner`||
|`Interstitial`||
|`RewardedVideo`||
|`RewardedInterstitial`||
|`AppOpen`||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobPrecisionType

How precisely [AdMobPaidEvent](general#admobpaidevent).value_micros is known. Mirrors Android
`AdValue.PrecisionType`/iOS `GADAdValuePrecision` directly - both platforms already use these same
ordinals, so no translation is needed.

These constants are referenced by the following structs:

* [AdMobPaidEvent](general#admobpaidevent)

<br>

|Member|Description|
|----|----|
|`Unknown`||
|`Estimated`||
|`PublisherProvided`||
|`Precise`||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobResult

The uniform success/failure envelope delivered to every async callback in this extension.
`error_message` and `sdk_error_code` are both absent on success. `sdk_error_code` carries Google's
own `LoadAdError`/`AdError` code verbatim when the failure came from the ad SDK itself; it is absent
when the extension rejected the call before ever reaching Google (see [AdMobError](general#admoberror) instead).

This struct is referenced by the following functions:

* [admob_app_open_ad_enable](app_open#admob_app_open_ad_enable)
* [admob_app_open_ad_load](app_open#admob_app_open_ad_load)
* [admob_app_open_ad_show](app_open#admob_app_open_ad_show)
* [admob_banner_create](banner#admob_banner_create)
* [admob_banner_create_ext](banner#admob_banner_create_ext)
* [admob_consent_request_info_update](consent#admob_consent_request_info_update)
* [admob_consent_load](consent#admob_consent_load)
* [admob_consent_show](consent#admob_consent_show)
* [admob_initialize](general#admob_initialize)
* [admob_interstitial_load](interstitial#admob_interstitial_load)
* [admob_interstitial_show](interstitial#admob_interstitial_show)
* [admob_rewarded_video_load](reward_video#admob_rewarded_video_load)
* [admob_rewarded_video_show](reward_video#admob_rewarded_video_show)
* [admob_rewarded_interstitial_load](reward_interstitial#admob_rewarded_interstitial_load)
* [admob_rewarded_interstitial_show](reward_interstitial#admob_rewarded_interstitial_show)

<br>

|Member|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the operation succeeded.|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The SDK's own error message. Only present on failure.|
|sdk_error_code|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Google's raw `LoadAdError`/`AdError` code. Only present when the<br>failure came from the SDK (not from this extension rejecting the call outright).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobReward

The reward earned from a rewarded video or rewarded interstitial ad. Mirrors Google's
`RewardItem.getAmount()`/`getType()` directly.

This struct is referenced by the following functions:

* [admob_rewarded_video_show](reward_video#admob_rewarded_video_show)
* [admob_rewarded_interstitial_show](reward_interstitial#admob_rewarded_interstitial_show)

<br>

|Member|Type|Description|
|----|----|----|
|amount|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The reward amount.|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The reward type, as configured for the ad unit in the AdMob dashboard.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobPaidEvent

Delivered by Google's `OnPaidEventListener` - always a success signal (the underlying SDK
event has no failure case), so unlike [AdMobResult](general#admobresult) there is no `success`/`error_message`
pair. `ad_type` and `ad_unit_id` are enrichment this extension adds so a single shared subscription
(see [admob_events_on_paid_event](general#admob_events_on_paid_event)) can tell which ad family and unit the impression came
from; the rest mirrors Google's `AdValue`/`AdapterResponseInfo` directly.

This struct is referenced by the following functions:

* [admob_events_on_paid_event](general#admob_events_on_paid_event)

<br>

|Member|Type|Description|
|----|----|----|
|ad_type|[AdMobAdType](general#admobadtype)|Which ad family the impression came from.|
|ad_unit_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ad unit ID the impression came from.|
|value_micros|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The estimated earned value, in micro-units of `currency_code`.|
|currency_code|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ISO 4217 currency code (e.g. `"USD"`).|
|precision|[AdMobPrecisionType](general#admobprecisiontype)|How precisely `value_micros` is known.|
|mediation_adapter_class_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The class name of the mediation adapter that served<br>the ad, or the AdMob network's own class name if no mediation was involved.|
|ad_source_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the ad source (network) that served the ad. Only<br>present when Google's `AdapterResponseInfo` was available for this impression.|
|ad_source_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the ad source that served the ad.|
|ad_source_instance_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the specific ad source instance/placement.|
|ad_source_instance_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the specific ad source instance/placement.|

<br>


---
