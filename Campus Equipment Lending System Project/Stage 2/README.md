# CS 564 Project Stage 2 - HR Database

## Instructions

1. **Create SQLite Database**:
   ```bash
   sqlite3 hr_database.db
   ```

2. **Create tables with exact schema**:
   ```sql
   CREATE TABLE regions (
     region_id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
     region_name text NOT NULL
   );
   
   CREATE TABLE countries (
     country_id text NOT NULL,
     country_name text NOT NULL,
     region_id INTEGER NOT NULL,
     PRIMARY KEY (country_id ASC),
     FOREIGN KEY (region_id) REFERENCES regions (region_id) ON DELETE CASCADE ON UPDATE CASCADE
   );
   
   -- Continue with other tables as specified in course instructions
   ```

3. **Import CSV data**:
   ```sql
   .mode csv
   .import '| tail -n +2 regions.csv' regions
   .import '| tail -n +2 countries.csv' countries
   .import '| tail -n +2 locations.csv' locations
   .import '| tail -n +2 departments.csv' departments
   .import '| tail -n +2 jobs.csv' jobs
   .import '| tail -n +2 employees.csv' employees
   .import '| tail -n +2 dependents.csv' dependents
   ```

4. **Verify data**:
   ```sql
   .tables
   SELECT COUNT(*) FROM employees;   -- should be 40
   SELECT COUNT(*) FROM dependents;  -- should be 30
   SELECT COUNT(*) FROM departments; -- should be 11
   SELECT COUNT(*) FROM jobs;        -- should be 19
   SELECT COUNT(*) FROM locations;   -- should be 7
   SELECT COUNT(*) FROM countries;   -- should be 25
   SELECT COUNT(*) FROM regions;     -- should be 4
   ```

## Files

- **CSV Files**: 7 original CSV files from the course zip
- **G11/**: Submission folder with 10 queries and group info
- **README.md**: This instruction file

## Submission

Zip the `G11/` folder and submit to Canvas.