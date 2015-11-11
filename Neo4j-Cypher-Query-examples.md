These queries are made to run on the current 3x3 road grid database, details in the Slack here: https://leighwebpros.slack.com/files/mikeaag/F0CCLA2R1/neo4j_db_details.txt. You need to change the end of the URL from /db/data to /browser.

Get everything:

`MATCH(n) RETURN n`

Get all junctions connected to junction 1:

`MATCH( (j:Junction {id:"1"}) -[:ROAD]-> jj ) RETURN j,jj`

Get all junctions connected to junctions connected to junction 1:

`MATCH( (j:Junction {id:"1"}) -[:ROAD]-> jj -[:ROAD]-> jjj ) RETURN j,jj,jjj`

Get only the junctions connected to junctions connected to junction 1, not junction 1 itself or the intermediate junctions

`MATCH( (j:Junction {id:"1"}) -[:ROAD]-> jj -[:ROAD]-> jjj ) RETURN jjj`

Get a table of all congestion values:

`MATCH( j-[rel:ROAD]->jj ) RETURN rel.congestion`

Get a table of all congestion values showing which junction IDs they go between:

`MATCH( j-[rel:ROAD]->jj ) RETURN j.id, jj.id, rel.congestion`

Set the congestion value on all roads: (this can also add new properties)

`MATCH (j -[rel:ROAD]-> jj) SET rel.congestion = "0.4" RETURN j,rel,jj`





Remove a property:

`MATCH (j -[rel:ROAD]-> jj) REMOVE rel.conjestion RETURN j,rel,jj`