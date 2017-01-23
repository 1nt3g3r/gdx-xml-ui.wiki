Common attributes are applied for all actors.

There are **transform** (define size and position) and **non-transform** (define name, visiblity, etc) attributes.

## Transform attributes
|Name         |Description                             |Usage example                 |Value Type               |
|-------------|----------------------------------------|------------------------------|-------------------------|
|width        |Set width (actor.setWidth())            |width="screenWidth*0.1"       |Evaluation               |
|height       |Set height (actor.setHeight())          |height="screenHeight*0.1"     |Evaluation               |
|size         |Set both width and height for actor     |size="screenWidth*0.15"       |Evaluation               |
|x            |Set X coordinate of actor (actor.setX())|x="parentWidth*0.05"          |Evaluation               |
|y            |Set Y coordinate of actor (actor.setY())|y="parentHeight*0.05"         |Evaluation               |
|scaleX       |Set scaleX for actor (actor.setScaleX())|scaleX="0.9"                  |Evaluation               |
|scaleY       |Set scaleY for actor (actor.setScaleY())|scaleY="0.8"                  |Evaluation               |
|scale        |Set both scaleX and scaleY for actor    |scale="0.7"                   |Evaluation               |
|rotation     |Set rotation in degrees (setRotation()) |rotation="90"                 |Evaluation               |
|originX      |Set originX (actor.setOriginX())        |originX="100"                 |Evaluation               |
|originY      |Set originY (actor.setOriginY())        |originY="50"                  |Evaluation               |
|origin       |Set origin (actor.setOrigin())          |origin="top|center"           |Align                    |
|alignPos     |Used for set position (see notes below) |alignPos="center"             |Align                    |
|position     |Set actor position (see notes below)    |position="bottom|left"        |Special (see notes)      |

#### Notes
* **Align type**. It's set libGDX **Align** named constants. Possible values: **left**, **right**, **top**, **bottom**, **center**, **topLeft**, **bottomLeft**, **topRight**, **bottomRight**. Values can be combined using **|** operator. For example, to use both **top** and **center** write **"top|center"**.

* If **alignPos** attribute is present, method **actor.setPosition(x, y, alignPos)** will be called. So, for example, if you want to set actor exactly in the center of parent, you can use next code:

```xml
...
x="parentWidth/2"    <!-- center X of parent -->
y="parentHeight/2"   <!-- center Y of parent -->
alignPos="center"    <!-- use center point of actor as align -->
...
```

* **position** attribute used to set actor position relative to parent. You can use next values (and combine them using **|**): **left**, **right**, **top**, **bottom**, **centerHorizontal**, **centerVertical**, **center**. For example, if you want to situate your actor exactly in top right corner of parent, write next code:

```xml
...
position="top|right" <!--Situate in top right corner-->
...
```

## Non-transform attributes

|Name         |Description                             |Usage example                 |Value Type               |
|-------------|----------------------------------------|------------------------------|-------------------------|
|name         |Set name (actor.setName())              |name="testName"               |String                   |
|debug        |Set debug (actor.setDebug())            |debug="true"                  |Boolean                  |
|touchable    |Set touchable (actor.setTouchable())    |touchable="childrenOnly"      |Touchable                |
|visible      |Set visibility (actor.setVisible()      |visible="false"               |Boolean                  |
|color        |Set color (actor.setColor())            |color="RED"                   |Color                    |
|toBack       |Call actor.toBack() method              |toBack="anyValue"             |*No value required*      |
|toFront      |Call actor.toFront() method             |toFront="anyValue"            |*No value required*      |
|zIndex       |Set Z index (actor.setZIndex(index))    |zIndex="10"                   |Integer                  |

#### Notes
* Color can be defined by his name (like "RED") or by HEX value ("FF0000FF")

* **toBack** and **toFront** attributes don't need any values. It's enough just to be present

