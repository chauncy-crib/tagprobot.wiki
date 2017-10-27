_Note: the implementation of this path planning architecture is currently in progress_

## High level

We take the tagpro map, and draw edges around the traversability boundary, separating traversable regions from non-traversable regions. The resulting drawing looks like this:

![](https://i.imgur.com/vbdHtB6.png)

This is represented as a graph, w

We will 