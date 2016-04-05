[Starling Manual](http://wiki.starling-framework.org/manual/start)

# Starling Image Loading #
+ **Embed**
~~~
[Embed(source = "../images/contents.png")]  
private static const Contents:Class;  
private var _contents:Image = new Image(Texture.fromEmbeddedAsset(Contents));  

addChild(_contents);  
~~~

+ **Loader**

