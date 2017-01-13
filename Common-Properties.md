## All non-transform properties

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
* **toBack** and **toFront** attributes don't need any values

## Transform properties
|Name         |Description                             |Usage example                 |Value Type               |
|-------------|----------------------------------------|------------------------------|-------------------------|
|width        |Set width (actor.setWidth())            |width="screenWidth*0.1"       |Evaluation               |