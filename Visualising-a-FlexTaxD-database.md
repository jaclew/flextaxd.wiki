# Visualising a FlexTaxD database
Visualisation of taxonomic databases is critical to understand the relation between different organisms and to overview modifications to the FlexTaxD database (Fdb). Using a GTDB-database (or any of the _Francisellaceae_ example datasets), a visualisation of the Fdb is performed through invoking the following command:

```flextaxd --db gtdb.fdb --vis_type --vis_node "Francisellaceae" --vis_depth 0```
![francisellaceae](https://user-images.githubusercontent.com/42406523/221138811-048763dc-395e-4434-b6bd-6d30e1b1ffe7.png)

The parameter `--vis_node` specifies which node to visualise from. Large databases are not feasable to visualise since they display too many nodes. The parameter `--vis_depth` controls how many levels of downstream nodes to visualise. When this parameter is set to 0, all levels are visualised.


