# Consent

## AdMob_Consent_RequestInfoUpdate [UPDATED]

Allows to set the mode of the consent request being used. This function allows you to debug different regions and EEA and NON-EEA and should be passed in as a 'AdMob_Consent_Mode_*' constant. This function should be called before 'AdMob_Consent_GetStatus' and 'AdMob_Consent_GetType' in order to get the correct output from both functions.

**Syntax:**

```gml
AdMob_Consent_RequestInfoUpdate(testing)
```

|Argument|Type|Description|
|---|---|---|
|testing|consent mode|The consent mode to use|

**Returns:**

```gml
N/A
```

**Triggers:**

```gml
Social Async Event
```
**<If succeeds\>**\
type: "AdMob_Consent_OnRequestInfoUpdated"

**<If fails\>**\
type: "AdMob_Consent_OnRequestInfoUpdateFailed"

errorCode {int}: the error code responsible for the failure

errorMessage {string}: the error message of the error code

## AdMob_Consent_GetStatus

Returns a constant representing the current status of the GDPR consent.

**Syntax:**

```gml
AdMob_Consent_GetStatus()
``` 

**Returns:**

```gml
{Consent status} The current status of the GDPR consent for this application.
```

**Notes:**

> If the status equals 'AdMob_Consent_Status_REQUIRED' then  we need to ask the user for GDPR consent.

**Replaces:**

```gml
GoogleMobileAds_ConsentUserInEEA()
```
and adds extra functionality.

## AdMob_Consent_GetType

Returns the answer given by the user to a previous GDPR consent request.

**Syntax:**

```gml
AdMob_Consent_GetType()
```

**Returns:**

```gml
{Consent Type} The constant representing the answer given by the user to the GDPR consent.
```

## AdMob_Consent_IsFormAvailable

Checks whether or not the GDPR consent form is available on this device.

**Syntax:**

```gml
AdMob_Consent_IsFormAvailable()
```

**Returns:**

```gml
{boolean}
```

## AdMob_Consent_Load [UPDATED]

Loads the consent form into memory so it can be displayed to the user. If you do not call this function before trying to show the GDPR consent, nothing will be shown.

**Syntax:**

```gml
AdMob_Consent_Load()
```

**Returns:**

```gml
N/A
```

**Triggers:**

```gml
Social Async Event
```

**<if succeeds\>**

type: "AdMob_Consent_OnLoaded"

**<if fails\>**

type: "AdMob_Consent_OnLoadFailed"\
errorCode {int}: the error code responsible for the failure\
errorMessage {string}: the error message of the error code

## AdMob_Consent_Show

Shows the consent form to the user. If you do not call the [AdMob_Consent_Load](AdMob_Consent_Load) function before trying to show the GDPR consent, nothing will be shown.

**Syntax:**

```gml
AdMob_Consent_Show()
```

**Returns:**

```gml
N/A
```

**Triggers:**

```gml
Social Async Event (type: "AdMob_Consent_OnShown")
```

**Replaces:**

```gml
GoogleMobileAds_ConsentFormShow(privacyPolicyURL, personalisedAds, noPersonalisedAds, adFree)
```

## AdMob_Consent_Reset

This function resets the consent status flag.

**Syntax:**

```gml
AdMob_Consent_Reset()
```

**Returns:**

```gml
N/A
```