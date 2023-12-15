<a id="top"></a>

# **Constants**

The following are the available constanst to use with the AdMob API.

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [AdMobErrors](constants#admoberrors)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMobErrors

These set of constants represent the values errors values that can return from the AdMob function calls.

These constants are referenced by the following functions:

* [AdMob_Banner_Create](banner#admob_banner_create)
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

<br>

|Member|Description|
|----|----|
|`ADMOB_OK`|There were no errors.|
|`ADMOB_ERROR_NOT_INITIALIZED`|The AdMob extension needs to be initialized prior to this call|
|`ADMOB_ERROR_INVALID_AD_ID`|The provided ad unit id is not valid.|
|`ADMOB_ERROR_AD_LIMIT_REACHED`|The limit of loaded ads for this specific type was reached.|
|`ADMOB_ERROR_NO_ADS_LOADED`|There are no loaded ads to be shown for this specific type.|
|`ADMOB_ERROR_NO_ACTIVE_BANNER_AD`|There is no active banner ad.|
|`ADMOB_ERROR_ILLEGAL_CALL`|The call you are trying to execute is illegal (used for functions that need to be called prior to initialization).|

<br>