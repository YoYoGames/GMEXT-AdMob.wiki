<a id="top"></a>

# **Targeting**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [AdMob_Targeting_COPPA](targeting#admob_targeting_coppa)
* [AdMob_Targeting_UnderAge](targeting#admob_targeting_underage)
* [AdMob_Targeting_MaxAdContentRating](targeting#admob_targeting_maxadcontentrating)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Targeting_COPPA

Toggles on/off ads for children. This function should be called BEFORE calling AdMob_Initialize.

> [!WARNING]
> Should be called before [AdMob_Initialize](general#admob_initialize).

<br>

**Syntax:**

> ```gml
> AdMob_Targeting_COPPA(COPPA)
> ```

|Argument|Type|Description|
|----|----|----|
|COPPA|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Targeting_UnderAge

Toggles on/off ads for under aged users. This function should be called BEFORE calling AdMob_Initialize.

> [!WARNING]
> Should be called before [AdMob_Initialize](general#admob_initialize).

<br>

**Syntax:**

> ```gml
> AdMob_Targeting_UnderAge(underAge)
> ```

|Argument|Type|Description|
|----|----|----|
|underAge|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Targeting_MaxAdContentRating

Allows for setting the maximum content rating of the ads to be displayed. This function should be called BEFORE calling AdMob_Initialize.

> [!WARNING]
> Should be called before [AdMob_Initialize](general#admob_initialize).

<br>

**Syntax:**

> ```gml
> AdMob_Targeting_MaxAdContentRating(contentRating)
> ```

|Argument|Type|Description|
|----|----|----|
|contentRating|[AdMobContentRating](constants#admobcontentrating)||

<br>

**Returns:**

> N/A

<br>

<br>