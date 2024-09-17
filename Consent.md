<a id="top"></a>

# **Consent**

This module contains functions related to requesting the user's consent.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [AdMob_Consent_RequestInfoUpdate](consent#admob_consent_requestinfoupdate)
* [AdMob_Consent_GetStatus](consent#admob_consent_getstatus)
* [AdMob_Consent_GetType](consent#admob_consent_gettype)
* [AdMob_Consent_IsFormAvailable](consent#admob_consent_isformavailable)
* [AdMob_Consent_Load](consent#admob_consent_load)
* [AdMob_Consent_Show](consent#admob_consent_show)
* [AdMob_Consent_Reset](consent#admob_consent_reset)
* [AdMob_Consent_Set_RDP](consent#admob_consent_set_rdp)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Consent_RequestInfoUpdate

This function requests a consent information update (this needs to be called prior to [AdMob_Consent_Load](consent#admob_consent_load)).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_Consent_RequestInfoUpdate(mode)
> ```

|Argument|Type|Description|
|----|----|----|
|mode|[AdMobConsentMode](constants#admobconsentmode)|The consent mode|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"AdMob_Consent_OnRequestInfoUpdated"`|

<br>

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"AdMob_Consent_OnRequestInfoUpdateFailed"`|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error code responsible for the failure|
|errorCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Consent_GetStatus

This function allows to set the mode of the consent request being used. This function allows you to debug different regions and EEA and NON-EEA and should be passed in as a [AdMobConsentMode](constants#admobconsentmode) constant.

This function should be called before [AdMob_Consent_GetStatus](consent#admob_consent_getstatus) and [AdMob_Consent_GetType](consent#admob_consent_gettype) in order to get the correct output from both functions.

> [!NOTE]
>
>  This function requires a previous call to [AdMob_Consent_RequestInfoUpdate](consent#admob_consent_requestinfoupdate).

<br>

**Syntax:**

> ```gml
> AdMob_Consent_GetStatus()
> ```

<br>

 <br>

<br>

**Returns:**

> [AdMobConsentStatus](constants#admobconsentstatus)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Consent_GetType

This function returns the answer given by the user to a previous GDPR consent request.

<br>

**Syntax:**

> ```gml
> AdMob_Consent_GetType()
> ```

<br>

 <br>

<br>

**Returns:**

> [AdMobConsentType](constants#admobconsenttype)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Consent_IsFormAvailable

This function checks whether or not the GDPR consent form is available on this device.

<br>

**Syntax:**

> ```gml
> AdMob_Consent_IsFormAvailable()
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

# AdMob_Consent_Load

This function loads the consent form into memory so it can be displayed to the user. If you do not call this function before trying to show the GDPR consent, nothing will be shown.

> [!NOTE]
>
>  This function requires a previous call to [AdMob_Consent_RequestInfoUpdate](consent#admob_consent_requestinfoupdate).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_Consent_Load()
> ```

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"AdMob_Consent_OnLoaded"`|

<br>

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"AdMob_Consent_OnLoadFailed"`|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error code responsible for the failure|
|errorCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Consent_Show

This function shows the consent form to the user. If you do not call the [AdMob_Consent_Load](consent#admob_consent_load) function before trying to show the GDPR consent, nothing will be shown.

> [!NOTE]
>
>  This function requires a previous call to [AdMob_Consent_Load](consent#admob_consent_load).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_Consent_Show()
> ```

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"AdMob_Consent_OnShown"`|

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

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Consent_Set_RDP

Enables or disables Restricted Data Processing (RDP) to comply with privacy regulations in specific U.S. states.

> [!NOTE]
>
>  Developers must determine the appropriate timing to activate RDP based on their application's compliance requirements.

<br>

**Syntax:**

> ```gml
> AdMob_Consent_Set_RDP(enable)
> ```

|Argument|Type|Description|
|----|----|----|
|enable|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Set to `true` to enable RDP, or `false` to disable it.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Versioning:**

* `1.4.0` - This function was **introduced**.

<br>

<br>