<a id="top"></a>

# **Banner**

This module contains functions for banner ads.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [~~AdMob_Banner_Init~~ :no_entry:](banner#admob_banner_init)
* [AdMob_Banner_Set_AdUnit](banner#admob_banner_set_adunit)
* [AdMob_Banner_Create](banner#admob_banner_create)
* [AdMob_Banner_Create_Ext](banner#admob_banner_create_ext)
* [AdMob_Banner_GetWidth](banner#admob_banner_getwidth)
* [AdMob_Banner_GetHeight](banner#admob_banner_getheight)
* [AdMob_Banner_Move](banner#admob_banner_move)
* [AdMob_Banner_Show](banner#admob_banner_show)
* [AdMob_Banner_Hide](banner#admob_banner_hide)
* [AdMob_Banner_Remove](banner#admob_banner_remove)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Banner_Init

> :no_entry: This function was **deprecated** with version 1.3.0.

This function initialises the target identifier for banner functions.

> [!NOTE]
>
>  Please refer to [AdMob_Banner_Set_AdUnit](banner#admob_banner_set_adunit) for more information.

<br>

**Syntax:**

> ```gml
> AdMob_Banner_Init(adUnitId)
> ```

|Argument|Type|Description|
|----|----|----|
|adUnitId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ad unit ID|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Versioning:**

* `1.3.0` - :no_entry: This function was **deprecated**.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Banner_Set_AdUnit

This function sets the target identifier for banner functions, Banner functions don't allow multiple preloaded identifiers.

<br>

**Syntax:**

> ```gml
> AdMob_Banner_Set_AdUnit(adUnitId)
> ```

|Argument|Type|Description|
|----|----|----|
|adUnitId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ad unit ID|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Versioning:**

* `1.3.0` - This function was **introduced**.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Banner_Create

This function creates a banner ad.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_Banner_Create(size, bottom)
> ```

|Argument|Type|Description|
|----|----|----|
|size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The type of the banner to be displayed.|
|bottom|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the banner should be placed at the bottom of the display.|

<br>

 <br>

<br>

**Returns:**

> [AdMobErrors](constants#admoberrors)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

This event is triggered if the awaited task succeeds.

|Key|Type|Description|
|----|----|----|
|type|[AdMobEvent](constants#admobevent)|The constant `ADMOB_EV_BANNER_LOADED`|

<br>

This event is triggered if the awaited task fails.

|Key|Type|Description|
|----|----|----|
|type|[AdMobEvent](constants#admobevent)|The constant `ADMOB_EV_BANNER_LOAD_FAILED`|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error code responsible for the failure|
|errorCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

<br>

This event is triggered if a banner ad was opened.

|Key|Type|Description|
|----|----|----|
|type|[AdMobEvent](constants#admobevent)|The constant `ADMOB_EV_BANNER_AD_OPENED`|

<br>

This event is triggered if a banner ad was closed.

|Key|Type|Description|
|----|----|----|
|type|[AdMobEvent](constants#admobevent)|The constant `ADMOB_EV_BANNER_AD_CLOSED`|

<br>

This event is triggered if a banner ad was clicked.

|Key|Type|Description|
|----|----|----|
|type|[AdMobEvent](constants#admobevent)|The constant `ADMOB_EV_BANNER_AD_CLICKED`|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Banner_Create_Ext

This function creates a banner ad with extended alignment options.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AdMob_Banner_Create_Ext(size, bottom, alignment)
> ```

|Argument|Type|Description|
|----|----|----|
|size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The type of the banner to be displayed.|
|bottom|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the banner should be placed at the bottom of the display.|
|alignment|[AdMobBannerAlignment](constants#admobbanneralignment)|The horizontal alignment to be used by the banner.|

<br>

 <br>

<br>

**Returns:**

> [AdMobErrors](constants#admoberrors)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

This event is triggered if the awaited task succeeds.

|Key|Type|Description|
|----|----|----|
|type|[AdMobEvent](constants#admobevent)|The constant `ADMOB_EV_BANNER_LOADED`|

<br>

This event is triggered if the awaited task fails.

|Key|Type|Description|
|----|----|----|
|type|[AdMobEvent](constants#admobevent)|The constant `ADMOB_EV_BANNER_LOAD_FAILED`|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error code responsible for the failure|
|errorCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

<br>

**Versioning:**

* `1.4.0` - This function was **introduced**.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Banner_GetWidth

This function gets the width of the currently loaded banner ad block. The value returned is in pixels.

> [!NOTE]
>
>  This function returns the width in screen pixels, it’s up to the developer to convert the value to the correct scale according to the render target being used.

<br>

**Syntax:**

> ```gml
> AdMob_Banner_GetWidth()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Banner_GetHeight

This function gets the height of the currently loaded banner ad block. The value returned is in pixels.

> [!NOTE]
>
>  This function returns the height in screen pixels, it’s up to the developer to convert the value to the correct scale according to the render target being used.

<br>

**Syntax:**

> ```gml
> AdMob_Banner_GetHeight()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Banner_Move

This function moves a banner that has been previously added. You supply a boolean that will determine if the banner should be placed at the bottom or at the top of the display.

<br>

**Syntax:**

> ```gml
> AdMob_Banner_Move(bottom)
> ```

|Argument|Type|Description|
|----|----|----|
|bottom|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the banner should be placed at the bottom of the display.|

<br>

 <br>

<br>

**Returns:**

> [AdMobErrors](constants#admoberrors)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Banner_Show

This function shows the currently active, but hidden, banner ad block. When called, the banner will be shown to the user again and will be able to receive input.

You can hide the banner again at any time using the [AdMob_Banner_Hide](banner#admob_banner_hide) function.

<br>

**Syntax:**

> ```gml
> AdMob_Banner_Show()
> ```

<br>

 <br>

<br>

**Returns:**

> [AdMobErrors](constants#admoberrors)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Banner_Hide

This function hides the currently active banner ad block. When called, the banner will be removed from the user’s view and will no longer receive input.

You can show the banner again at any time using the [AdMob_Banner_Show](banner#admob_banner_show) function.

<br>

**Syntax:**

> ```gml
> AdMob_Banner_Hide()
> ```

<br>

 <br>

<br>

**Returns:**

> [AdMobErrors](constants#admoberrors)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AdMob_Banner_Remove

This function removes the currently active banner from the app. If you call this function then want to show ads again, you must call the [AdMob_Banner_Create](banner#admob_banner_create) function first to add a new banner to the display.

<br>

**Syntax:**

> ```gml
> AdMob_Banner_Remove()
> ```

<br>

 <br>

<br>

**Returns:**

> [AdMobErrors](constants#admoberrors)

<br>

<br>