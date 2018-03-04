A register model is a tree and so it is possible to read/write multiple selected registers from the tree.

-----------------------------------------
| Task | Effect On DUT | Effect On Model |
|------|---------------|-----------------|
| model.load(handle, selector) | Read all the selected children below the node from the DUT | Compares against the regsiter model |
| model.store(handle, selector) | Write all the selected children below the node to the DUT | No Change |