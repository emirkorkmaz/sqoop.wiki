The command for importing data to hive is pretty much same. We're just adding the --hive-import parameter

`sudo -u sqoop sqoop import --connect jdbc:mysql://localhost/movielens --username root --password root --table movies -m 1 --hive-import`  

Pay attention to destination folder at HDFS. Since we are importing data to Hive, destination is selected as Hive's default folder which is managed by Hive and makes our imported table "Hive Managed!"
Metadata of movies table is automatically created at Metastore and table is ready for query thru Hive

![The Command](https://github.com/emirkorkmaz/sqoop/blob/master/misc/images/sqoop1-11.png)  
![Hive Warehouse](https://github.com/emirkorkmaz/sqoop/blob/master/misc/images/sqoop1-13.png)  
![Metastore](https://github.com/emirkorkmaz/sqoop/blob/master/misc/images/sqoop1-14.png)  
![Hue](https://github.com/emirkorkmaz/sqoop/blob/master/misc/images/sqoop1-12.png)  

