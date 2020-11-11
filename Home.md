
![Projecting On A Cube](https://i.imgur.com/7Cqrcqq.png)

## Geoids on a map

The following picture shows the geoid faces 0 and 1, the first cell on face 1 is subdivided several times:

![Geoid 0 and 1 on the world map](https://i.imgur.com/6Aks5ep.png)

## Faces

The following picture shows how the globe is projected onto the 6 faces of the cube, labeling the geoid faces, projection planes and UV mapping directions. It is intended to be printed out, cut along the dotted line and wrapped in a cube.

![Geoid Projections](https://i.imgur.com/6P5pENR.png)

The meaning of the symbols on each face are:

* face 0 has longitude 0, latitude 0 in its center.  The rest of the faces wind around the cube along the cutout.
* in the top-right is the face number as used in the geoid package
* in the bottom left is the UV axis, indicating the mapping and direction of the U and V coordinates on the plane itself.
* in the middle is the 2D plane projection for that face in a coordinate system where X points towards the viewer, Y points to the left and Z points up. the plus and minus signs indicate that the projection goes along the axis (plus) or in the opposite direction (minus).  The first axis corresponds to the U coordinate and the second to the V coordinate.
* in the thick line in the middle indicates the Hilbert winding of the top-level part for that face.

## Average Sizes

`approximate-area-for-level` and `approximate-area-for-geoid` can be used to determine the approximate area of a geoid at a given level, the square root of that number is the size of the geoid side.

| Level | Area |Size |
| ----- | ----:| ----:|
|0|74 mm²|8.5mm|
|1|296 mm²|17 mm|
|8|4.8 m²|2.2 m|
|9|19.3 m²|4.4 m|
|10|77 m²|8.8 m|
|11|309 m²|17.6 m|
|12|1239 m²|35.2 m|
|13|4959 m²|70.4 m|
|14|19837 m²|140.8 m|
|15|79348 m²|281.6 m|