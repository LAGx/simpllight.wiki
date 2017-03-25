# BASE CLASSES:

## class BaseObject

This class has just a texture, position of this texture(relative by center) and blit() 
for bliting this texture.

## class DynamicObject :public BaseObject
Add phisic dynamic body.
Has a constructor:
DynamicObject(b2World* World, sf::Vector2f initCord, std::string texture, std::string name, figureType type, float figureSize = 0, bool isSensor = false);

type of figure:
tringle, pentagon, intnugon - make equilateral figures, where length from center to corner equal figureSize.Texture have to be square.
rect - make phisic body by side of texture. FigureSize - indent by size for shadow.
circle - figureSize - radius. Texture have to be square.

## class StaticObject :public BaseObject
Add phisic static body.

type of figure:
tringle, pentagon, intnugon - make equilateral figures, where length from center to corner equal figureSize.Texture have to be square.
rect - make phisic body by side of texture. FigureSize - indent by size for shadow.
circle - figureSize - radius.Texture have to be square.
![](https://pp.userapi.com/c639430/v639430914/15177/kWvOyHERQGc.jpg)

# ANOTHER CLASSES:
