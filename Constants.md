<a id="top"></a>

# **Constants**

The following are the available constants to use with the AdMob API.

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [AdMobErrors](constants#admoberrors)
* [AdMobBanner](constants#admobbanner)
* [AdMobBannerAlignment](constants#admobbanneralignment)
* [AdMobContentRating](constants#admobcontentrating)
* [AdMobConsentStatus](constants#admobconsentstatus)
* [AdMobConsentType](constants#admobconsenttype)
* [AdMobConsentMode](constants#admobconsentmode)
* [AdMobAdValuePrecision](constants#admobadvalueprecision)
* [AdMobEvent](constants#admobevent)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobErrors

This set of constants represents the error values that can be returned from the AdMob function calls.

These constants are referenced by the following functions:

* [AdMob_SetTestDeviceId](general#admob_settestdeviceid)
* [AdMob_Banner_Create](banner#admob_banner_create)
* [AdMob_Banner_Create_Ext](banner#admob_banner_create_ext)
* [AdMob_Banner_Move](banner#admob_banner_move)
* [AdMob_Banner_Show](banner#admob_banner_show)
* [AdMob_Banner_Hide](banner#admob_banner_hide)
* [AdMob_Banner_Remove](banner#admob_banner_remove)
* [AdMob_Interstitial_Load](interstitial#admob_interstitial_load)
* [AdMob_Interstitial_Show](interstitial#admob_interstitial_show)
* [AdMob_RewardedVideo_Load](reward_video#admob_rewardedvideo_load)
* [AdMob_RewardedVideo_Show](reward_video#admob_rewardedvideo_show)
* [AdMob_RewardedInterstitial_Load](reward_interstitial#admob_rewardedinterstitial_load)
* [AdMob_RewardedInterstitial_Show](reward_interstitial#admob_rewardedinterstitial_show)
* [AdMob_AppOpenAd_Enable](app_open#admob_appopenad_enable)
* [AdMob_AppOpenAd_Disable](app_open#admob_appopenad_disable)
* [AdMob_AppOpenAd_Load](app_open#admob_appopenad_load)
* [AdMob_AppOpenAd_Show](app_open#admob_appopenad_show)

<br>

|Member|Description|
|----|----|
|`ADMOB_OK`|There were no errors.|
|`ADMOB_ERROR_NOT_INITIALIZED`|The AdMob extension needs to be initialized prior to this call.|
|`ADMOB_ERROR_INVALID_AD_ID`|The provided ad unit ID is not valid.|
|`ADMOB_ERROR_AD_LIMIT_REACHED`|The limit of loaded ads for this specific type was reached.|
|`ADMOB_ERROR_NO_ADS_LOADED`|There are no loaded ads to be shown for this specific type.|
|`ADMOB_ERROR_NO_ACTIVE_BANNER_AD`|There is no active banner ad.|
|`ADMOB_ERROR_ILLEGAL_CALL`|The call you are trying to execute is illegal (used for functions that need to be called prior to initialization).|
|`ADMOB_ERROR_NULL_VIEW_HANDLER`|The view handler responsible for rendering the ads is not available (only available on Android).|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobAdValuePrecision

This set of constants represents the precision type of the reported ad value.

These constants are referenced by the following functions:

* [AdMob_Events_OnPaidEvent](general#admob_events_onpaidevent)

<br>

|Member|Description|
|----|----|
|`ADMOB_ADVALUE_PRECISION_UNKNOWN`|An unknown precision type.|
|`ADMOB_ADVALUE_PRECISION_ESTIMATED`|An ad value estimated from aggregated data.|
|`ADMOB_ADVALUE_PRECISION_PRECISE`|The precise value paid for this ad.|
|`ADMOB_ADVALUE_PRECISION_PUBLISHER_PROVIDED`|A publisher-provided ad value, such as manual CPMs in a mediation group.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobBanner

This set of constants represents the various types of available banner.

<br>

|Member|Description|
|----|----|
|`AdMob_Banner_NORMAL`|Normal sized banner (320x50 dp)|
|`AdMob_Banner_LARGE`|Large sized banner (320x100 dp)|
|`AdMob_Banner_MEDIUM`|IAB medium rectangle (300x250 dp)|
|`AdMob_Banner_FULL`|IAB full-size banner (468x60 dp - tablets only)|
|`AdMob_Banner_LEADERBOARD`|IAB leaderboard (728x90 dp - tablets only)|
|`AdMob_Banner_SMART`|A dynamic size banner (deprecated, see `AdMob_Banner_ADAPTIVE`)|
|`AdMob_Banner_ADAPTIVE`|A dynamically sized banner|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobBannerAlignment

This set of constants represents the banner alignment style.

These constants are referenced by the following functions:

* [AdMob_Banner_Create_Ext](banner#admob_banner_create_ext)

<br>

|Member|Description|
|----|----|
|`ADMOB_BANNER_ALIGNMENT_LEFT`|Left-aligns the banner being created|
|`ADMOB_BANNER_ALIGNMENT_CENTER`|Center-aligns the banner being created|
|`ADMOB_BANNER_ALIGNMENT_RIGHT`|Right-aligns the banner being created|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobContentRating

This set of constants represents the various types of possible content ratings for ads.

These constants are referenced by the following functions:

* [AdMob_Targeting_MaxAdContentRating](targeting#admob_targeting_maxadcontentrating)

<br>

|Member|Description|
|----|----|
|`AdMob_ContentRating_GENERAL`|Content suitable for general audiences.|
|`AdMob_ContentRating_PARENTAL_GUIDANCE`|Content suitable for most audiences with parental guidance.|
|`AdMob_ContentRating_TEEN`|Content suitable for teen and older audiences.|
|`AdMob_ContentRating_MATURE_AUDIENCE`|Content suitable only for mature audiences.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobConsentStatus

This set of constants represents the various consent statuses.

These constants are referenced by the following functions:

* [AdMob_Consent_GetStatus](consent#admob_consent_getstatus)

<br>

|Member|Description|
|----|----|
|`AdMob_Consent_Status_UNKNOWN`|Consent status is unknown.|
|`AdMob_Consent_Status_NOT_REQUIRED`|User consent not required.|
|`AdMob_Consent_Status_REQUIRED`|User consent required but not yet obtained.|
|`AdMob_Consent_Status_OBTAINED`|User consent obtained. Personalized vs non-personalized undefined.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobConsentType

This set of constants represents the given consent types.

These constants are referenced by the following functions:

* [AdMob_Consent_GetType](consent#admob_consent_gettype)

<br>

|Member|Description|
|----|----|
|`AdMob_Consent_Type_UNKNOWN`|Consent type is unknown (before consent was requested).|
|`AdMob_Consent_Type_NON_PERSONALIZED`|Consent was given for non-personalized ads.|
|`AdMob_Consent_Type_PERSONALIZED`|Consent was given for personalized ads.|
|`AdMob_Consent_Type_DECLINED`|Consent was declined for any kind of ads.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobConsentMode

This set of constants represents the consent mode (these are used for testing porpuses).

These constants are referenced by the following functions:

* [AdMob_Consent_RequestInfoUpdate](consent#admob_consent_requestinfoupdate)

<br>

|Member|Description|
|----|----|
|`AdMob_Consent_Mode_DEBUG_GEOGRAPHY_DISABLED`|Debug Geography disabled.|
|`AdMob_Consent_Mode_DEBUG_GEOGRAPHY_EEA`|Geography appears as in EEA for debug devices.|
|`AdMob_Consent_Mode_DEBUG_GEOGRAPHY_NOT_EEA`|Geography appears as not in EEA for debug devices.|
|`AdMob_Consent_Mode_DEBUG_GEOGRAPHY_REGULATED_US_STATE`|Geography appears as in a regulated US State for debug devices.|
|`AdMob_Consent_Mode_PRODUCTION`|Same as `AdMob_Consent_Mode_DEBUG_GEOGRAPHY_DISABLED`, used for production.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobEvent

This set of constants represents all the available event types that can be created by the AdMob extension.
They are the value assigned to the `type` member of the [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) when an [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) is triggered.

These constants are referenced by the following functions:

* [AdMob_Banner_Create](banner#admob_banner_create)
* [AdMob_Banner_Create_Ext](banner#admob_banner_create_ext)
* [AdMob_Interstitial_Load](interstitial#admob_interstitial_load)
* [AdMob_Interstitial_Show](interstitial#admob_interstitial_show)
* [AdMob_RewardedVideo_Load](reward_video#admob_rewardedvideo_load)
* [AdMob_RewardedVideo_Show](reward_video#admob_rewardedvideo_show)
* [AdMob_RewardedInterstitial_Load](reward_interstitial#admob_rewardedinterstitial_load)
* [AdMob_RewardedInterstitial_Show](reward_interstitial#admob_rewardedinterstitial_show)
* [AdMob_AppOpenAd_Enable](app_open#admob_appopenad_enable)
* [AdMob_AppOpenAd_Load](app_open#admob_appopenad_load)
* [AdMob_AppOpenAd_Show](app_open#admob_appopenad_show)
* [AdMob_Consent_RequestInfoUpdate](consent#admob_consent_requestinfoupdate)
* [AdMob_Consent_Load](consent#admob_consent_load)
* [AdMob_Consent_Show](consent#admob_consent_show)
* [AdMob_Events_OnPaidEvent](general#admob_events_onpaidevent)

<br>

|Member|Description|
|----|----|
|`ADMOB_EV_INITIALIZED`|The extension was successfully initialised.|
|`ADMOB_EV_CONSENT_INFO_UPDATED`|The consent information was updated.|
|`ADMOB_EV_CONSENT_INFO_UPDATE_FAILED`|The consent information failed to update.|
|`ADMOB_EV_CONSENT_LOADED`|The consent form loaded successfully.|
|`ADMOB_EV_CONSENT_LOAD_FAILED`|The consent form failed to load.|
|`ADMOB_EV_CONSENT_SHOWED`|The consent form was properly shown.|
|`ADMOB_EV_CONSENT_SHOW_FAILED`|The consent form failed to show.|
|`ADMOB_EV_BANNER_LOADED`|The banner ad loaded successfully.|
|`ADMOB_EV_BANNER_LOAD_FAILED`|The banner ad failed to load.|
|`ADMOB_EV_BANNER_AD_CLICKED`|The banner ad was clicked.|
|`ADMOB_EV_BANNER_AD_CLOSED`|The banner ad was closed.|
|`ADMOB_EV_BANNER_AD_OPENED`|The banner ad was opened.|
|`ADMOB_EV_INTERSTITIAL_LOADED`|The insterstitial ad loaded successfully.|
|`ADMOB_EV_INTERSTITIAL_LOAD_FAILED`|The insterstitial ad failed to load.|
|`ADMOB_EV_INTERSTITIAL_SHOWED`|The insterstitial ad was properly shown.|
|`ADMOB_EV_INTERSTITIAL_SHOW_FAILED`|The insterstitial ad failed to show.|
|`ADMOB_EV_INTERSTITIAL_DISMISSED`|The insterstitial ad was dismissed.|
|`ADMOB_EV_REWARDED_LOADED`|The rewarded ad loaded successfully.|
|`ADMOB_EV_REWARDED_LOAD_FAILED`|The rewarded ad failed to load.|
|`ADMOB_EV_REWARDED_SHOWED`|The rewarded ad was properly shown.|
|`ADMOB_EV_REWARDED_SHOW_FAILED`|The rewarded ad failed to show.|
|`ADMOB_EV_REWARDED_DISMISSED`|The rewarded ad was dismissed.|
|`ADMOB_EV_REWARDED_REWARD`|The rewarded ad was fully watched and the user should be rewarded.|
|`ADMOB_EV_REWARDED_INTERSTITIAL_LOADED`|The rewarded interstitial ad loaded successfully.|
|`ADMOB_EV_REWARDED_INTERSTITIAL_LOAD_FAILED`|The rewarded interstitial ad failed to load.|
|`ADMOB_EV_REWARDED_INTERSTITIAL_SHOWED`|The rewarded interstitial ad was properly shown.|
|`ADMOB_EV_REWARDED_INTERSTITIAL_SHOW_FAILED`|The rewarded interstitial ad failed to show.|
|`ADMOB_EV_REWARDED_INTERSTITIAL_DISMISSED`|The rewarded interstitial ad was dismissed.|
|`ADMOB_EV_REWARDED_INTERSTITIAL_REWARD`|The rewarded interstitial ad was fully watched and the user should be rewarded.|
|`ADMOB_EV_APP_OPEN_LOADED`|The app open ad loaded successfully.|
|`ADMOB_EV_APP_OPEN_LOAD_FAILED`|The app open ad failed to load.|
|`ADMOB_EV_APP_OPEN_SHOWED`|The app open ad was properly shown.|
|`ADMOB_EV_APP_OPEN_SHOW_FAILED`|The app open ad failed to show.|
|`ADMOB_EV_APP_OPEN_DISMISSED`|The app open ad was dismissed.|
|`ADMOB_EV_PAID`|The displayed ad was estimated to have earned money.|

<br>