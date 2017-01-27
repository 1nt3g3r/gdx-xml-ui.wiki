XUI files can contain definitions of widgets, variables, assets. To simplify work with these files there are some naming conventions that are described below.

## Widgets
Widget names starts from uppercase letter. For example, **Actor**, **Group**. Code example:

``` xml
<!-- Very simple actor without additional params -->
<Actor/>
```

## Variables and assets
Variables and asset tag names starts from lowercase letter. For example **var**, **drawable**. Code example:
``` xml
<!-- Variable definition -->
<var name="defaultPad" value="10"/>

<!-- Color definiton -->
<color name="GRAY" value="aaaaaa"/>
```

## Attribute names
All atributes in widget, variables and asset definitions always started from lowercase letter and have camelCase if two or more words in attribute name. Code example:
``` xml
<!-- Group definition with nested actor -->
<Group
    name="root"
    width="screenWidth"
    height="screenHeight">

    <!-- Nested actor. See to scaleX and scaleY - they have camelCase -->
    <Actor
        name="nestedActor"
        width="100"
        height="100"
        scaleX="0.9"
        scaleY="0.8"/>
</Group>
```

## Attribute values
There are no special requirements how to name attribute values (exclude some predefined values, like color names).