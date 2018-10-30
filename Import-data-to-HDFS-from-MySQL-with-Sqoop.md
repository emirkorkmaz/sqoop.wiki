It is pretty simple

`sudo -u sqoop sqoop import --connect jdbc:mysql://localhost/movielens --username root --password root --table movies --target-dir /user/sqoop/movielens/movies -m 1`

