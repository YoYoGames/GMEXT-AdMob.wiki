# Settings Functions

## AdMob_Settings_SetMuted

This method provides control over muting the sound when playing rewarded video ads. This method will trigger a reload of the current Interstitial and RewardedVideo ads.

**Syntax:**

```gml
AdMob_Settings_SetMuted(enable)
```

|Argument|Type|Description|
|---|---|---|
|enable|boolean|true →  on; false → off|

**Returns:**

```gml
N/A
```

## AdMob_Settings_SetVolume

This method provides control over the sound’s loudness when playing rewarded video ads. This method will trigger a reload of the current Interstitial and RewardedVideo ads.

**Syntax:**

```gml
AdMob_Settings_SetVolume(amount)
```

|Argument|Type|Description|
|---|---|---|
|amount|Real [0-1]|The amount to set the volume to.|

**Returns:**

```gml
N/A
```