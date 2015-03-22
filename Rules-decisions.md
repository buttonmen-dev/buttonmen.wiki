This page is an incomplete list of decisions about the rules of Button Men as implemented in this codebase, with links to tickets where those decisions were discussed.

## Trip attacks

* Does the attacking die split on an unsuccessful trip attack where one die is radioactive?  Yes.  Radioactive triggers at attack time, not capture time.  See [#1432](https://github.com/buttonmen-dev/buttonmen/issues/1432)
* Does a morphing trip die morph as the result of an unsuccessful trip attack?  No.  Morphing triggers at capture time, not at attack time.  See [#802](https://github.com/buttonmen-dev/buttonmen/issues/802)
