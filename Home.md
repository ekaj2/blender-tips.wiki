# Cycles Baking

You *can* use tangent space baking to bake bevel correctly. 

* When using "Cage", the extrusion and cage object properties operate separately...if the cage is not specified, the extrusion is used, otherwise the cage object is used (and the extrusion means nothing)
* When using an image texture node with normal maps, set it to **Non-Color Data**!
* To bake the procedural bump map, you will need to send it to the displacement material output property. Normal inputs to shaders don't work with the baking. For more info, see [this useful thread](https://blenderartists.org/forum/showthread.php?348799-Baking-Cycles-Procedural-Normals-to-Texture/page2).
* Cycles bake uses the *rendered* appearance when baking. When baking AO, for example, you should disable rendering for cage and low poly objects...

Useful tutorials:

Blender developer overview of cycles normal baking:

https://www.youtube.com/watch?v=jOMnNb82DRI

Game asset baking tutorials:

https://www.youtube.com/watch?v=wHmw783xreY

Baking tools:

http://awesomebump.besaba.com/

http://www.xnormal.net/Downloads.aspx (Windows only)

Baking curvature/edge map with AO bake output:

* invert the normals to bake AO into the hard edges instead of the crevices
* combine both bakes (inverted, not-inverted) as black and white with gray as the middle value

https://www.youtube.com/watch?v=RhMEBKuPYXY&feature=youtu.be