_Note: the implementation of this path planning architecture is currently in progress_

## Motivation

There are two primary motivations for this path planning architecture.

1. **Computational efficiency**: Running A-star through the tile-grid is slow when the bot must travel a long distance to reach its goal
2. **Path smoothing**: Running A-star through tile grid assumes at each step our bot only travels up, down, left, right, and diagonally. Our bot can actually travel in any direction, which is reflected by this path planning design.

## Traversability boundary

We take the tagpro map, and draw edges around the traversability boundary, separating traversable regions from non-traversable regions. The resulting drawing looks like this (the boundary is purple):

![](https://i.imgur.com/vbdHtB6.png)

This is represented as a graph, where lines are edges, and line-intersections are vertices. This graph is referred to as the **traversability-boundary**.

## Polygons

We use the traversability-boundary and perform a Constrained Delaunay triangulation to create **polygons**:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/d/db/Delaunay_circumcircles_vectorial.svg/500px-Delaunay_circumcircles_vectorial.svg.png)

Our particular Delaunay implementation comes from [this paper](http://www.cs.uu.nl/geobook/interpolation.pdf).

## Poly-points

The center-of-mass of each polygon is known as a **poly-point**.

## Poly-point A-star

We will then perform A-star through the poly-points, where two poly-points have an edge between them if the polygons share a side.

## Controls

We then pick the next poly-point on the path and seek toward it (see #222). We assume that one of the four arrow keys should be held down until we reach the target (for example, if the target is right and slightly up, we would hold the right arrow key). We then use physics simulations to determine how often to hold the other arrow key (in this case, the up arrow key), and then tap the key between 0-100% of the time (using the simulations to determine which percentage will result in us reach the destination).