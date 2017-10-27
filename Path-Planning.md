_Note: the implementation of this path planning architecture is currently in progress_

## Traversability boundary

We take the tagpro map, and draw edges around the traversability boundary, separating traversable regions from non-traversable regions. The resulting drawing looks like this (the boundary is purple):

![](https://i.imgur.com/vbdHtB6.png)

This is represented as a graph, where lines are edges, and line-intersections are vertices. This graph is referred to as the **traversability-boundary**.

## Polygons

We use the traversability-boundary and perform a Delaunay triangulation to create **polygons**:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/d/db/Delaunay_circumcircles_vectorial.svg/500px-Delaunay_circumcircles_vectorial.svg.png)

Our particular Delaunay implementation comes from [this paper](http://www.cs.uu.nl/geobook/interpolation.pdf).

## Poly-points

The center-of-mass of each polygon is known as a **poly-point**

## Poly-point A-star

We will then perform A-star through the poly-points, where two poly-points have an edge between them if the polygons share a side.

## Controls

We then pick the next poly-point on the path and seek toward it (see #222 for how this is done)