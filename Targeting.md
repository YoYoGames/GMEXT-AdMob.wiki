<a id="top"></a>

# **Targeting**

This module contains functions for targeting ads to specific audiences.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [AdMob_Targeting_COPPA](targeting#admob_targeting_coppa)
* [AdMob_Targeting_UnderAge](targeting#admob_targeting_underage)
* [AdMob_Targeting_MaxAdContentRating](targeting#admob_targeting_maxadcontentrating)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Targeting_COPPA

This function toggles on/off ads for children.

> [!WARNING]
>
>  This function should be called before [AdMob_Initialize](general#admob_initialize).

<br>

**Syntax:**

> ```gml
> AdMob_Targeting_COPPA(COPPA)
> ```

|Argument|Type|Description|
|----|----|----|
|COPPA|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether COPPA targeted advertising should be enabled|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Targeting_UnderAge

This function toggles on/off ads for under aged users.

> [!WARNING]
>
>  This function should be called before [AdMob_Initialize](general#admob_initialize).

<br>

**Syntax:**

> ```gml
> AdMob_Targeting_UnderAge(underAge)
> ```

|Argument|Type|Description|
|----|----|----|
|underAge|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether under-age ads should be enabled|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Targeting_MaxAdContentRating

This function allows setting the maximum content rating of the ads to be displayed.

> [!WARNING]
>
>  This function should be called before [AdMob_Initialize](general#admob_initialize).

<br>

**Syntax:**

> ```gml
> AdMob_Targeting_MaxAdContentRating(contentRating)
> ```

|Argument|Type|Description|
|----|----|----|
|contentRating|[AdMobContentRating](constants#admobcontentrating)|The maximum content rating|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>