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
Used to render scene\
Inherit GameObject\
Only one can by main(ontput to display)\
Contain projection type\
Render resolution\
projection matrix\
viev matrix

* **Logger**\
desc \
designed to log internas processes\
log file cleared on start if Output.File choosen

static constructor instalize class\
non static constructor used for creating modules instances

Output [Console File None]\
levels [3.info(Debug) 2.warning 1.error 0.critical]\
All data storage in array <LogEntry> where LogEntry { sender, time, severenety, message, from }

log = new Logger(sender);\
usage\
log.Info\
log.Warning\
log.Error(message,from);\
log.Critical

* **Settings**\
singleton class\
require ini-parser to parse ini config\
program contain default config file\
uses external config for custom settings