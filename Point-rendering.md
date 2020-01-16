This page describes how landmark points are rendered as "spots" in the BigWarp windows.

## Transform

The BigWarp [`currentTransform`](https://github.com/saalfeldlab/bigwarp/blob/master/src/main/java/bigwarp/BigWarp.java#L233) 
is an `InvertibleRealTransform` whose forward direction maps points from target to moving space*, and whose inverse direction maps points from moving to target space.

*This may seem counter-intuitive, but is because [transforming moving *images* to target space requires transforming *points* from target to moving space](https://github.com/bogovicj/transforms_tutorial/blob/master/resources/2019_DAIS.pdf) 

## Landmarks

Moving and target landmarks are stored in the [`LandmarkTableModel`](https://github.com/saalfeldlab/bigwarp/blob/master/src/main/java/bigwarp/landmarks/LandmarkTableModel.java).

Landmarks are in the *physical* (not pixel) space of the moving and physical images, and there are three distinct spaces in which points can live:

1) Moving image space
2) Transformed moving image space
3) Target (fixed) image space

Landmarks in moving image space are stored in [`movingPts`](https://github.com/saalfeldlab/bigwarp/blob/master/src/main/java/bigwarp/landmarks/LandmarkTableModel.java#L64),
landmarks in transformed moving image space in
[`warpedPoints`](https://github.com/saalfeldlab/bigwarp/blob/master/src/main/java/bigwarp/landmarks/LandmarkTableModel.java#L85), 
and landmarks in target image space in [`targetPts`](https://github.com/saalfeldlab/bigwarp/blob/master/src/main/java/bigwarp/landmarks/LandmarkTableModel.java#L65).

### Landmark placement

#### Moving

When a landmark `p` is placed in moving image space:

1) `p` is added to the `movingPts` list directly (in physical units).
2) The warped point is [set if its available](https://github.com/saalfeldlab/bigwarp/blob/master/src/main/java/bigwarp/landmarks/LandmarkTableModel.java#L711), or [flagged to be updated when needed](https://github.com/saalfeldlab/bigwarp/blob/master/src/main/java/bigwarp/landmarks/LandmarkTableModel.java#L713).                                                                                                                   

#### Transformed moving

When a landmark `p` is placed in transformed moving space:

1) `p` is added to the `warpedPoints` list directly.
2) `p` is transformed through the *forward* `currentTransform` and the result is added to `movingPts`

#### Target

When a landmark `p` is placed in target space:

1) `p` is added directly to `targetPts`s