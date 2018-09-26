Here’s a first draft:
----
**FILES**: 01-09
* intro, goals, requirements, etc.
* Docker, Postgres and R
* Pose a big question (a goal for the whole investigation)
----
**FILES**: 11-19
* retrieving one table
  - Limit rows: filter / WHERE
  - Limit columns: select / SELECT
  - Mapping data types from SQL to R
  - Column name mapping in SQL and R
  - Calculating new variables: mutate and ? 
* Overview of dplyr -> SQL command mapping
----
**FILES**: 21-29
* Hygiene
  - passwords — how to store them
  - how to avoid abusing shared resources
  - table indexes
* Data catalog
  - What’s in a database
  - Finding traps 
    - name reuse
    - ER diagram 
----
**FILES**: 31-39
* Joins
  - kinds: left, right, anti, etc.
  - order of joins
  - explain (belongs with table indexes or here?)
* Dividing the work between R and the DBMS
  - What should stay on the server / DBMS side
  - What goes on the R side
  - Criteria:
    - Legibility
    - code for humans versus code for computers
    - one-time use for exploration versus repeated / scheduled use
* Taking advantage of the R function library
  - Beyond dplyr
  - lubridate
  - stringr 
----
**FILES**: 41-49
* Advanced topics
  - explain plans 
  - instrumentation: adding timings to your code
  - DB privileges (important if you want to create staging tables in the DB)