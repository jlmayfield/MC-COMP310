# Problem Set 1

Develop SQL queries for the follow. As is the case with all programming tasks, it is very helpful to build and test complex queries from iteratively, smaller parts. Do not hesitate to start with queries that return part of what you want and build from there. This can mean excluding columns or artificially restricting rows (i.e. only one year). As you go, continue to ask and answer the question, "How can I validate my query and determine if it is, in fact, giving me the data I want?"

Work out the query in your sqlite browser interface, then record it in single file, either Markdown (.md) or sql (.sql). Add that file to the assignment repo and submit that.

The names for all the tables in the baseball databank begin with `baseballdatabank_`. That part of the name is omitted in what follows. For example a reference to people is really a reference to the table `baseballdatabank_people`.

1. From people, get the playerID, their name as *Last, First* (one string), and their batting and throwing handedness.
2. From team, get the year, league, teamID, teamName, wins, loses, and winning percentage (wins/games played)
3. Restrict both of the above to the years 1995 to 2005 (inclusive).
4. Get the playerID for Mark McGuire.
5. Get all the batting data for Mark McGuire
6. For every season/stint of Mark McGuire's career get his batting average, total bases, slugging percentage, and runs created. Include along with these all the base stats needed to calculate those stats as well as his playerID, the year, stint number, and team.
7. Sort the results of the above to display best to work years in terms of slugging.
8. Get the same data as the previous query but for Sammy Sosa.

