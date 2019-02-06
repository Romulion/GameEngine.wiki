* **Scene**\
Scene data container\
_Contain _\
List GameObject\
List rendable - objects for camera rendering\
Camera - main rendering camera\
Light - light sources\
UI - elements for ui rendering\
_Methods_

* **GameObject**\
Contains node Hierarchy tree information\
Required for positioning objects\
automatically added to GameObject class on adding to scene\
all transformation perfoming thru this class\
_Contains_\
Object Name\
Transformation position\
GameObject parent = link to parent (root object for objects without parent)\
List<GameObject> childs = link to childs

* **Transformation**\
Contain and perform object transformation\
localTransform - writeble local transformation matrix\
globalTransform - readonly; recalculated on local change; used in rendering

* **Camera**\
Represent rendering perspective\
Inherit GameObject
Contain projection type\
Render resolution\
projection matrix\
viev matrix

