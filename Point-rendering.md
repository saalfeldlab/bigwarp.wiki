This page describes how landmark points are rendered as "spots" in the BigWarp windows.

## Landmarks

Moving and target landmarks are stored in the [`LandmarkTableModel`](https://github.com/saalfeldlab/bigwarp/blob/master/src/main/java/bigwarp/landmarks/LandmarkTableModel.java).

Landmarks are in the *physical* (not pixel) space of the moving and physical images, and there are three distinct spaces in which points can live:

1) Moving image space
2) Transformed moving image space
3) Target (fixed) image space

Landmarks in moving image space are stored in [`movingPts`](https://github.com/saalfeldlab/bigwarp/blob/master/src/main/java/bigwarp/landmarks/LandmarkTableModel.java#L64),
landmarks in transformed moving image space in
[`warpedPoints`](https://github.com/saalfeldlab/bigwarp/blob/master/src/main/java/bigwarp/landmarks/LandmarkTableModel.java#L85), 
and landmarks in target image space in [`targetPoints`](https://github.com/saalfeldlab/bigwarp/blob/master/src/main/java/bigwarp/landmarks/LandmarkTableModel.java#L65).

