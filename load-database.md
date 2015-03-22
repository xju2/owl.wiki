# Load database
* python3.4 read_movies movies
* python3.4 read_users final_users
* python3.4 read_rates final_comments
* python3.4 update_movies

# or
* mysqldump -u username -p -v olddatabase > olddbdump.sql
* mysqladmin -u username -p create newdatabase
* mysql -u username -p newdatabase < olddbdump.sql


