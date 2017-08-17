First, some constants to define our runtime(s) in terms of:

- **N** - The number of tiles across one dimension of `tagpro.map`. There are ~= N<sup>2</sup>  total tiles
- **P** - The number of permanently non-traversable tiles
- **E** - The number of temporarily non-traversable tiles
- **S** - The number of temporarily non-traversable tiles that have transitioned state.
- **A** - The length of the path our bot has calculated
- **CPTL**/**PPCL** - Defined throughout project