# Preparation
Change shell user to _postgres_:  
`sudo -i -u postgres`  

***
  
# Access
## Create a new user
`createuser username`
## List all databases
`\l`
## Create a new database
`createdb dbname`
## switch to db
`\c dbname`
## run .sql file from command line
`psql -h host -U username -d myDataBase -a -f init.sql`
## SQL statements
First, enter psql  
`sudo -u postgres psql`
### Change a user's password
`ALTER USER username WITH ENCRYPTED PASSWORD 'password';`
### Grant (all) privileges to a user
`GRANT ALL PRIVILEGES ON DATABASE dbname TO username;`

***

# Data
## Move a table to a different database
`pg_dump -t table_to_copy source_db | psql target_db`
## SQL statements
First, enter psql  
`sudo -u postgres psql`
### Copy content into a table from .csv
`COPY tablename FROM '/path/to/records.csv' CSV HEADER;`
### List all primary keys
`SELECT conrelid::regclass AS table_name,  
       conname AS primary_key,
       pg_get_constraintdef(oid)
FROM   pg_constraint
WHERE  contype = 'p'
AND    connamespace = 'public'::regnamespace
ORDER  BY conrelid::regclass::text, contype DESC;`
### Add a primary key to a table
`ALTER TABLE tablename ADD PRIMARY KEY ("column1","column2");`
### Delete a table
If you don't find yourself in the DB you want, type and run `\q` to go back to the main shell, then log into the desired db using `psql -d dbname`  
`DROP TABLE tablename;`






