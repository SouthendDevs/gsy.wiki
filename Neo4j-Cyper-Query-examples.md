Get everything:

`MATCH(n) RETURN n`

Get all junctions connected to junction 1:

`MATCH( (j1:Junction {id:"1"}) -[:ROAD]-> j ) RETURN j1,j`

Get all junctions connected to junctions connected to junction 1:

`MATCH( (j1:Junction {id:"1"}) -[:ROAD]-> j -[:ROAD]-> jj ) RETURN j1,j,jj`

Get a table of all "conjestion" values:

`MATCH( n-[rel:ROAD]->m ) RETURN rel.conjestion`

Get a table of all "conjestion" values showing which junction IDs they go between:

`MATCH( j1-[rel:ROAD]->j2 ) RETURN j1.id, j2.id, rel.conjestion`

Set the congestion value on all roads:

`MATCH (j -[rel:ROAD]-> j2) SET rel.congestion = "0.4" RETURN j,rel,j`