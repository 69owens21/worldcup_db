# World Cup Database

## Description
This project consists of a PostgreSQL database and a set of Bash scripts designed to parse, insert, and query data from the 2014 and 2018 Men's World Cup tournaments. It was built to demonstrate proficiency in database normalization, automated data migration, and advanced SQL querying.

The project takes a raw `.csv` file of game results, uses a Bash script to parse the data and populate two relational tables (`teams` and `games`), and uses a second Bash script to extract highly specific statistics using complex SQL commands.

## Features
* **Automated Data Migration:** The `insert_data.sh` script reads `games.csv` line-by-line, dynamically checks for existing records to prevent duplicates, and populates the database using foreign key relationships.
* **Relational Database Design:** A normalized database structure linking a `teams` table to a `games` table, ensuring data integrity.
* **Advanced SQL Queries:** The `queries.sh` script executes complex queries directly from the command line, utilizing `INNER JOIN`s, `UNION`s, aggregate functions (`SUM`, `AVG`, `MAX`, `COUNT`), mathematical rounding, and wildcard filtering (`LIKE`).

## Files Included
* **games.csv:** The source dataset containing the year, round, winner, opponent, and goal counts for each match.
* **insert_data.sh:** The executable Bash script responsible for truncating the tables and cleanly inserting all data from the CSV.
* **queries.sh:** The executable Bash script that runs data analysis and outputs specific tournament statistics.

## Technologies Used
* **Bash Scripting:** File parsing, `while` loops, conditional `if/else` statements, and variable assignment.
* **PostgreSQL:** Relational schema design, primary/foreign keys, subqueries, and advanced data extraction.
* **Linux Command Line:** Executing scripts, piping data, and managing standard output.

## Setup and Usage

**1. Create the Database Structure**
Log into PostgreSQL and create the database and tables (assumes a `teams` table with `team_id` and `name`, and a `games` table linked via `winner_id` and `opponent_id`).

**2. Insert the Data**
Ensure the script has execution permissions and run it to populate the database:
```bash
chmod +x insert_data.sh
./insert_data.sh
3. Query the Data
Run the queries script to view the tournament statistics:

Bash
chmod +x queries.sh
./queries.sh
