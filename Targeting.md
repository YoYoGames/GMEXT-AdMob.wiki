# Targeting

## AdMob_Targeting_COPPA

Toggles on/off ads for children. This function should be called BEFORE calling [AdMob_Initialize](AdMob_Initialize).

**Syntax:**

```gml
AdMob_Targeting_COPPA(enable)
```

|Argument|Type|Description|
|---|---|---|
|enable|Boolean|true →  on; false → off; (default: false)|

**Returns:**

```gml
N/A
```

## AdMob_Targeting_UnderAge

Toggles on/off ads for under aged users. This function should be called BEFORE calling [AdMob_Initialize](AdMob_Initialize).

**Syntax:**

```gml
AdMob_Targeting_UnderAge(enable)
```

|Argument|Type|Description|
|---|---|---|
|enable|Boolean|true →  on; false → off; (default: false)|

**Returns:**

```gml
N/A
```

## AdMob_Targeting_MaxAdContentRating

Allows for setting the maximum content rating of the ads to be displayed. This function should be called BEFORE calling [AdMob_Initialize](AdMob_Initialize).

**Syntax:**

```gml
AdMob_Targeting_MaxAdContentRating(maxRating)
```

|Argument|Type|Description|
|---|---|---|
|maxRating|Content Rating|The content rating setting to use (default: AdMob_ContentRating_GENERAL)|

**Returns:**

```gml
N/A
```

