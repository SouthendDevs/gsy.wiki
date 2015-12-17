These queries are made to run on the current 3x3 road grid database, details in the Slack here: https://leighwebpros.slack.com/files/mikeaag/F0CCLA2R1/neo4j_db_details.txt. You need to change the end of the URL from /db/data to /browser.

Get everything:

`MATCH(n) RETURN n`

Get all junctions connected to junction 1:

`MATCH( (j:Junction {id:"1"}) -[:ROAD]-> jj ) RETURN j,jj`

You can also use WHERE:

`MATCH( (j:Junction) -[ROAD]-> jj ) WHERE j.id="1" RETURN j,jj`

Get all junctions connected to junctions connected to junction 1:

`MATCH( (j:Junction {id:"1"}) -[:ROAD]-> jj -[:ROAD]-> jjj ) RETURN j,jj,jjj`

Get only the junctions connected to junctions connected to junction 1, not junction 1 itself or the intermediate junctions - but junction 1 itself is included because you can hop back to 1 from an intermediate junction e.g. j1 > j2 > j1. Also notice that node/relation types do not have to be specified

`MATCH( (j {id:"1"}) --> jj --> jjj ) RETURN jjj`

This is equivalent, but ignores the direction:

`MATCH( (j {id:"1"}) -- jj -- jjj ) RETURN jjj`

Get a table of all congestion values:

`MATCH( j-[r:ROAD]->jj ) RETURN r.congestion`

Equivalent, ignoring relation types:

`MATCH( j-[r]->jj ) RETURN r.congestion`

Get a table of all congestion values showing which junction IDs they go between:

`MATCH( fromJ-[r:ROAD]->toJ ) RETURN fromJ.id, toJ.id, r.congestion`

Get a table of all congestion values of roads coming OUT of junction 5:

`MATCH( fromJ-[r:ROAD]->toJ ) WHERE fromJ.id="5" RETURN fromJ.id, toJ.id, r.congestion`

Get a table of all congestion values of roads going IN to junction 5:

`MATCH( fromJ-[r:ROAD]->toJ ) WHERE toJ.id="5" RETURN fromJ.id, toJ.id, r.congestion`

Get a table of all congestion values of roads going IN or OUT of junction 5:

`MATCH( fromJ-[r:ROAD]->toJ ) WHERE fromJ.id="5" OR toJ.id="5" RETURN fromJ.id, toJ.id, r.congestion`

You can also specify relations without specifying the direction by missing off the > or <: (in this case it's hard to tell which road is which in the output table)

`MATCH( j-[r:ROAD]-jj ) WHERE j.id="5" RETURN j.id, jj.id, r.congestion`

Set the congestion value on all roads coming OUT of junction 5: (this can also add new properties)

`MATCH (j5 -[r:ROAD]-> jj) WHERE j5.id="5" SET rel.congestion = "0.3" RETURN j5,r,jj`





Remove a property:

`MATCH (j -[rel:ROAD]-> jj) REMOVE rel.conjestion RETURN j,rel,jj`