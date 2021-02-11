Discussion about the processing done as part of https://github.com/MapServer/MapServer/pull/5854.

Below is a 6-frame animation that shows the process implemented in the pull request. Green points are start vertices for a feature, red points are end vertices and blue points are intermediate nodes.

1. The raw feature and associated points.
2. Compute Thiessen Polygon using GEOS (version 3.5 or higher).
3. Remove any lines that aren't contained completely in the original feature (edge intersection).
4. Run GEOS line merge to create new features from fragments created in step 3 (more blue, less green/red).
5. Run a process to remove dangling lines that aren't main - that is lines that where either the starting or ending vertex is not shared with another line. We're trying to limit the number of green and red vertices.
6. Run the process described in 5 again and finally label.
 
Notes:

* The process to remove dangling lines runs a GEOS line merge at the end of each iteration.
* The trick seems to be knowing how many times to the dangling line removal process or identifying a different/better algorithm. The current code uses a ratio of the number of lines resulting from step 3 and the number of lines (initially) from step 4 and (subsequently) step 5. As the resulting geometry is simplified by removing dangling lines that ratio move towards 0. The current code sets a threshold of 0.10 (so 10%) to stop the de-dangling process.

![Medial axis approximation animation (6 frames).](http://maps1.dnr.state.mn.us/mapserver/medial-axis-process.gif)
