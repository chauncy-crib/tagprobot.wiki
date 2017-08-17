First, some constants to define our runtime(s) in terms of:

- **N** - The number of tiles across one dimension of `tagpro.map`. There are ~= N<sup>2</sup>  total tiles
- **P** - The number of permanently non-traversable tiles
- **E** - The number of temporarily non-traversable tiles
- **S** - The number of temporarily non-traversable tiles that have transitioned state.
- **A** - The length of the path our bot has calculated
- **CPTL**/**PPCL** - Defined throughout project

The runtime of our A* algorithm is presently unknown. Let's call it **R**.

The runtime of our botloop with visualizations on is:

**O(E*CPTL^2 + R + A)**

The runtime of our botloop with visualizations off is:

**O(E + S*CPTL^2 + R)**