# Adjacency List Model
* By adding parent_id to the folders table, we can created a linked list of data that can represent infinite depth.
* By Normalization (3NF), avoided data duplication and ensured that updating a tag name happens in exactly one place.
* we also consider Materialized Paths (storing a path like /1/5/12/) for faster "get all descendants" queries, but Adjacency Lists are the standard for write-heavy systems.


