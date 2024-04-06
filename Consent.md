<a id="top"></a>

# **Consent**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [AdMob_Consent_RequestInfoUpdate](consent#admob_consent_requestinfoupdate)
* [AdMob_Consent_GetStatus](consent#admob_consent_getstatus)
* [AdMob_Consent_GetType](consent#admob_consent_gettype)
* [AdMob_Consent_IsFormAvailable](consent#admob_consent_isformavailable)
* [AdMob_Consent_Load](consent#admob_consent_load)
* [AdMob_Consent_Show](consent#admob_consent_show)
* [AdMob_Consent_Reset](consent#admob_consent_reset)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Consent_RequestInfoUpdate

Requests a consent information update (this needs to be called prior to [AdMob_Consent_Load](consent#admob_consent_load))

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_Consent_RequestInfoUpdate(mode)
> ```

|Argument|Type|Description|
|----|----|----|
|mode|[AdMobConsentMode](constants#admobconsentmode)||

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_Consent_OnRequestInfoUpdated"`|

<br>

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_Consent_OnRequestInfoUpdateFailed"`|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error code responsible for the failure|
|errorCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Consent_GetStatus

Allows to set the mode of the consent request being used. This function allows you to debug different regions and EEA and NON-EEA and should be passed in as a 'AdMob_Consent_Mode_*' constant. This function should be called before AdMob_Consent_GetStatus and AdMob_Consent_GetType in order to get the correct output from both functions.

> [!INFO]
> Requires a previous call to [AdMob_Consent_RequestInfoUpdate](consent#admob_consent_requestinfoupdate)

<br>

**Syntax:**

> ```gml
> AdMob_Consent_GetStatus()
> ```

<br>

**Returns:**

> [AdMobConsentStatus](constants#admobconsentstatus)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Consent_GetType

Returns the answer given by the user to a previous GDPR consent request.

<br>

**Syntax:**

> ```gml
> AdMob_Consent_GetType()
> ```

<br>

**Returns:**

> [AdMobConsentType](constants#admobconsenttype)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Consent_IsFormAvailable

Checks whether or not the GDPR consent form is available on this device.

<br>

**Syntax:**

> ```gml
> AdMob_Consent_IsFormAvailable()
> ```

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Consent_Load

Loads the consent form into memory so it can be displayed to the user. If you do not call this function before trying to show the GDPR consent, nothing will be shown.

> [!INFO]
> Requires a previous call to [AdMob_Consent_RequestInfoUpdate](consent#admob_consent_requestinfoupdate)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_Consent_Load()
> ```

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_Consent_OnLoaded"`|

<br>

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_Consent_OnLoadFailed"`|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error code responsible for the failure|
|errorCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Consent_Show

Shows the consent form to the user. If you do not call the AdMob_Consent_Load function before trying to show the GDPR consent, nothing will be shown.

> [!INFO]
> Requires a previous call to [AdMob_Consent_Load](consent#admob_consent_load)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_Consent_Show()
> ```

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_Consent_OnShown"`|

<br>

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"AdMob_Consent_OnShowFailed"`|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error code responsible for the failure|
|errorCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Consent_Reset

This function resets the consent status flag.

<br>

**Syntax:**

> ```gml
> AdMob_Consent_Reset()
> ```

<br>

**Returns:**

> N/A

<br>

<br>