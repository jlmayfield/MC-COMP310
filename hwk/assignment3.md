# Problem Set 3

Develop SQL queries for the follow. As is the case with all programming tasks, it is very helpful to build and test complex queries from iteratively, smaller parts. Do not hesitate to start with queries that return part of what you want and build from there. This can mean excluding columns or artificially restricting rows (i.e. only one year). As you go, continue to ask and answer the question, "How can I validate my query and determine if it is, in fact, giving me the data I want?"

Work out the query in your sqlite browser interface, then record it in single file, either Markdown (.md) or sql (.sql). Add that file to the assignment repo and submit that.

The names for all the tables in the baseball databank begin with `baseballdatabank_`. That part of the name is omitted in what follows. For example a reference to people is really a reference to the table `baseballdatabank_people`.

Let's explore batting performance of all-stars vs. regular batters. Here are a few constraints on this investigation:

* Year - 1982
* Only batters that had at least 400 plate appearances (PA = AB + BB + HBP + SF + SH)
* Compute slugging (see Problem Set 1) for each batter
* National League only

Our goal is two separate queries: one for all-stars and one for non-all stars. Sort by slugging (high to low). Both queries should return the following columns:

* (two columns) First and last name
* (two columns) team name and year (yes it's 1982, just include it)
* (one column) stint
* (one column) plate appearances
* (six columns) slugging and all the stats used to compute it (H, AB, 2B, 3B, HR)

1. Write the query for all-stars.
2. Write the query for non-all stars.
