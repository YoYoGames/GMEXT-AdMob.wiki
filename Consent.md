<a id="top"></a>

# **Consent**

Functions for requesting and reading the user's consent status via Google's User Messaging
Platform (UMP), for GDPR/CCPA compliance.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [admob_consent_request_info_update](consent#admob_consent_request_info_update)
* [admob_consent_get_status](consent#admob_consent_get_status)
* [admob_consent_get_type](consent#admob_consent_get_type)
* [admob_consent_is_form_available](consent#admob_consent_is_form_available)
* [admob_consent_load](consent#admob_consent_load)
* [admob_consent_show](consent#admob_consent_show)
* [admob_consent_reset](consent#admob_consent_reset)
* [admob_consent_set_rdp](consent#admob_consent_set_rdp)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [AdMobConsentDebugGeography](consent#admobconsentdebuggeography)
* [AdMobConsentStatus](consent#admobconsentstatus)
* [AdMobConsentType](consent#admobconsenttype)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_consent_request_info_update

Requests the user's current consent status from Google's User Messaging Platform (UMP). Call
this before any other function in this module - [admob_consent_get_status](consent#admob_consent_get_status)/
[admob_consent_get_type](consent#admob_consent_get_type)/[admob_consent_is_form_available](consent#admob_consent_is_form_available) all report
`[AdMobConsentStatus](consent#admobconsentstatus).Unknown`/`[AdMobConsentType](consent#admobconsenttype).Unknown`/`false` until this
has completed successfully at least once.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> admob_consent_request_info_update(debug_geography, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|debug_geography|[AdMobConsentDebugGeography](consent#admobconsentdebuggeography)|A debug geography to simulate (this<br>device is automatically registered as a test device for the simulation), or<br>[AdMobConsentDebugGeography](consent#admobconsentdebuggeography).Disabled for real, non-debug behavior.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the request completes or fails.|

<br>

**Returns:**

> [AdMobError](general#admoberror)

[AdMobError](general#admoberror).Ok if the request was accepted, an error code
otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the consent info request completes or fails.

|Key|Type|Description|
|----|----|----|
|result|[AdMobResult](general#admobresult)|The request outcome.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_consent_get_status

Gets the user's current consent status, as of the last
[admob_consent_request_info_update](consent#admob_consent_request_info_update) call.

<br>

**Syntax:**

> ```gml
> admob_consent_get_status()
> ```

<br>

**Returns:**

> [AdMobConsentStatus](consent#admobconsentstatus)

The current consent status.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_consent_get_type

Gets a coarse classification of the user's consent choice. This is an extension-defined
convenience derived from the platform consent APIs - current Google UMP does not itself expose a
personalized/non-personalized/declined classification, so treat this as a best-effort helper, not
an official Google value.

<br>

**Syntax:**

> ```gml
> admob_consent_get_type()
> ```

<br>

**Returns:**

> [AdMobConsentType](consent#admobconsenttype)

The classified consent type.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_consent_is_form_available

Checks whether a consent form is available to load, as of the last
[admob_consent_request_info_update](consent#admob_consent_request_info_update) call.

<br>

**Syntax:**

> ```gml
> admob_consent_is_form_available()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if a consent form is available.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_consent_load

Loads the consent form, so it's ready to present with [admob_consent_show](consent#admob_consent_show).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> admob_consent_load(callback)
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

# admob_consent_show

Presents the consent form previously loaded with [admob_consent_load](consent#admob_consent_load).
> [!NOTE]
>
>  If no form is currently loaded, this silently does nothing - `callback` never fires. Always
> wait for a successful [admob_consent_load](consent#admob_consent_load) callback first.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> admob_consent_show(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the consent form is dismissed.|

<br>

**Returns:**

> [AdMobError](general#admoberror)

[AdMobError](general#admoberror).Ok if the show request was accepted, an error
code otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the user dismisses the consent form.

|Key|Type|Description|
|----|----|----|
|result|[AdMobResult](general#admobresult)|The outcome.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_consent_reset

Resets all locally-stored consent state, as if the app were freshly installed. Intended for
testing the consent flow.

<br>

**Syntax:**

> ```gml
> admob_consent_reset()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# admob_consent_set_rdp

Sets the "Restricted Data Processing" flag Google's SDK attaches to ad requests, for CCPA
compliance when a user has opted out of the sale of their personal information.

<br>

**Syntax:**

> ```gml
> admob_consent_set_rdp(enabled)
> ```

|Argument|Type|Description|
|----|----|----|
|enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` to request restricted data processing on future ad requests.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobConsentDebugGeography

A geography to simulate for consent-flow testing, used by
[admob_consent_request_info_update](consent#admob_consent_request_info_update). Values match Android
`ConsentDebugSettings.DebugGeography` and iOS `UMPDebugGeography`.

These constants are referenced by the following functions:

* [admob_consent_request_info_update](consent#admob_consent_request_info_update)

<br>

|Member|Description|
|----|----|
|`Disabled`|No debug geography - use the device's real location.|
|`EEA`|Simulate a location inside the European Economic Area.|
|`NotEEA`|Simulate a location outside the EEA. Deprecated by Google - use `Other` instead.|
|`RegulatedUSState`|Simulate a location in a regulated US state.|
|`Other`|Simulate a location outside the EEA and not a regulated US state.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobConsentStatus

The user's consent status, as returned by [admob_consent_get_status](consent#admob_consent_get_status). Values follow
Android's `ConsentInformation.ConsentStatus` numbering.

These constants are referenced by the following functions:

* [admob_consent_get_status](consent#admob_consent_get_status)

<br>

|Member|Description|
|----|----|
|`Unknown`|Consent status is unknown - [admob_consent_request_info_update](consent#admob_consent_request_info_update) hasn't<br>completed successfully yet.|
|`NotRequired`|Consent is not required for this user.|
|`Required`|Consent is required but has not yet been given.|
|`Obtained`|Consent has been given (or is not required and has been acknowledged).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobConsentType

An extension-defined classification of the user's consent choice, returned by
[admob_consent_get_type](consent#admob_consent_get_type). Current Google UMP does not expose this classification directly
- do not assume it is derived the same way on every platform.

These constants are referenced by the following functions:

* [admob_consent_get_type](consent#admob_consent_get_type)

<br>

|Member|Description|
|----|----|
|`Unknown`|The consent type could not be classified.|
|`NonPersonalized`|The user consented to non-personalized ads only.|
|`Personalized`|The user consented to personalized ads.|
|`Declined`|The user declined to consent (ads cannot be shown).|

<br>


---
