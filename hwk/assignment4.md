# Problem Set 4

Develop SQL queries for the follow. As is the case with all programming tasks, it is very helpful to build and test complex queries from iteratively, smaller parts. Do not hesitate to start with queries that return part of what you want and build from there. This can mean excluding columns or artificially restricting rows (i.e. only one year). As you go, continue to ask and answer the question, "How can I validate my query and determine if it is, in fact, giving me the data I want?"

Work out the query in your sqlite browser interface, then record it in single file, either Markdown (.md) or sql (.sql). Add that file to the assignment repo and submit that.

The names for all the tables in the baseball databank begin with `baseballdatabank_`. That part of the name is omitted in what follows. For example a reference to people is really a reference to the table `baseballdatabank_people`.

We're working towards a project where we use a high-level language to give users the ability to specify the key values of a query without having to touch the SQL. For example, one might like to get a career breakdown for a batter that includes stats for each year of their career as well as career (or career so far) totals. So, let's start by getting such a query for a specific player: Mark McGwire.

Your query should generate the following information for every season in McGwire's career and the same stats for his whole career. The result of the query should be a single table ordered by year with the career total values in the final row.

* First and last name
* year (null for aggregate)
* team name (null for aggregate)
* Hits, At-bats, homeruns, walks
* Plate appearances, batting average, slugging, runs created, and on base percentage

As always, build and test your query incrementally. To keep the query general, assume he was traded in one or more seasons. For practice, find out if and when he was traded mid-season.

## Computed Statistics

$$BA = \dfrac{H}{AB}$$

$$PA = AB + BB + HBP + SF + SH$$

$$TB = 1B + 2 \cdot 2B + 3 \cdot 3B + 4 \cdot HR$$

$$SLG = \dfrac{TB}{AB}$$

$$RC = \dfrac{(H + BB) \cdot TB}{AB + BB}$$

$$OBP = \dfrac{H + BB + HBP}{AB + BB + HBP + SF}$$
