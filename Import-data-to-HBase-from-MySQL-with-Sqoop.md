Again utilizing sqoop for importing data to HBase, that is a NoSQL database, is pretty handy.
Here, all we need to care about is how we'll transform our relational data to HBase's row key, column family and column format.

Within this workout, we have a table called ratings structured as below  
+----+---------+----------+--------+---------------------+  
| id | user_id | movie_id | rating | rated_at            |  
+----+---------+----------+--------+---------------------+  
|  1 |     196 |      242 |      3 | 1997-12-04 07:55:49 |  
|  2 |     186 |      302 |      3 | 1998-04-04 11:22:22 |  
|  3 |      22 |      377 |      1 | 1997-11-06 23:18:36 |  
|  4 |     244 |       51 |      2 | 1997-11-26 21:02:03 |  
|  5 |     166 |      346 |      1 | 1998-02-01 21:33:16 |  
+----+---------+----------+--------+---------------------+  

Simply the are records of rated movies in user basis.
I want to store it in HBase per user, hence i would user user_id as row key and create a column family as rating to store movie_id and rating.    

Here we go!  
First define our table in HBase, using hbase shell  
![Create table](https://github.com/emirkorkmaz/sqoop/blob/master/misc/images/hbase-7.png)  

Then build the sqoop import command matching with simple design above and then execute it   
Pay attention to add user_id column -it is actually our row key- to --columns part. Otherwise, sqoop will raise a value error and yarn will terminate the job after 3 retries.  
`sqoop import --connect jdbc:mysql://localhost/movielens --username root --password root --table ratings --columns "user_id,movie_id,rating" --hbase-table ratings_by_user --column-family rating --hbase-row-key user_id -m 1`  

![1](https://github.com/emirkorkmaz/sqoop/blob/master/misc/images/hbase-3.png)  
![2](https://github.com/emirkorkmaz/sqoop/blob/master/misc/images/hbase-4.png)  

Check the table contents in HBase thru shell or Hue
![3](https://github.com/emirkorkmaz/sqoop/blob/master/misc/images/hbase-5.png)  
![4](https://github.com/emirkorkmaz/sqoop/blob/master/misc/images/hbase-6.png)  


