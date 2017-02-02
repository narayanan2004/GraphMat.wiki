# GraphMat 

## File reading

We support many formats for reading in graph files. Currently, the only restriction is that vertices be numbered from 1, 2 .. <nvertices>. 
* **To read in text format with no header**
`    1 2 1
    2 3 2`

    This edgelist has two edges 1 -> 2 with weight 1 and 2 -> 3 with weight 2. If the name of the file is "edgefile0", load this as follows - 

`     GraphMat::edgelist_t<int> E;
     GraphMat::load_edgelist("edgefile", &E, false, false, true); //the three boolean parameters are: binaryformat, header, edgeweights_present
    GraphMat::Graph<vertex_property, int> G;
    G.MTXFromEdgelist(E);
    E.clear();
`
* **To read in text format with a <nvertices nvertices nedges> header**

    Change GraphMat::load_edgelist("edgefile", &E, false, false, true); to 
    
    GraphMat::load_edgelist("edgefile", &E, false, true, true); 

* **To read in text format with no header and no edge weights**

    Change GraphMat::load_edgelist("edgefile", &E, false, false, true); to 

    GraphMat::load_edgelist("edgefile", &E, false, false, false); 

    