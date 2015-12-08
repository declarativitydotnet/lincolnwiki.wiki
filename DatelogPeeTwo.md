<!-- Name: DatelogPeeTwo -->
<!-- Version: 6 -->
<!-- Last-Modified: 2009/07/21 05:42:18 -->
<!-- Author: palvaro -->
## boon's semantics

2 table types: hard and soft state.  event tables are a special case of soft state where lifetime=0.

quite a few rule types:


 1. hard state rules
  * all hard tables.  materialized views, basically.  
  * need to track derivations.
 2. pure soft state rules
  * soft head
  * at least one soft body pred
 3. derived soft state rules
  * soft head
  * only hard body
  * a view!
  * not well-described
 4. archival soft state rule
  * hard head
  * at least one soft body pred

it is complex, but it makes a lot of sense.

we've dispensed with soft state (except in the case of events), so we won't deal with that yet.  which means:

 1. hard state rules
 2. event rules -- all events
 3. views -- soft head, hard body
 4. archival -- hard head, and part of body is soft.
