# Starling Animation #
+ **Code**

~~~
[Embed(source = "TextureAtlas.xml", mimeType="application/octet-stream")]
private static const AtlasXml:Class;
		
[Embed(source = "../images/flight_animation.png")]
private static const AtlasTexture:Class;



private var _texture:Texture = Texture.fromEmbeddedAsset(AtlasTexture);
private var _xml:XML = XML(new AtlasXml());
private var _atlas:TextureAtlas = new TextureAtlas(_texture, _xml);
		
private var _movie:MovieClip = new MovieClip(_atlas.getTextures("flight_"), 4);


Starling.juggler.add(_movie);
addChild(_movie);
~~~



+ **xml**
~~~
<TextureAtlas imagePath="atlas.png">
    <SubTexture name="flight_00" x="0"   y="0" width="76" height="62" />
    <SubTexture name="flight_01" x="76"  y="0" width="76" height="62" />
    <SubTexture name="flight_02" x="152" y="0" width="76" height="62" />
    <SubTexture name="flight_03" x="228" y="0" width="76" height="62" />
    <!-- ... -->
</TextureAtlas>
~~~
