AFAIK, Sqoop does not have such built-in function.  
However, since Impala is able to use Hive's metastore, simply importing data to Hive shall work fine.  
All we need to do is "connect impala shell and force it to refresh metadata"  

Take a look!  

![Invalidate](https://github.com/emirkorkmaz/sqoop/blob/master/misc/images/sqoop1-15.png)  
![There you go](https://github.com/emirkorkmaz/sqoop/blob/master/misc/images/sqoop1-16.png)  

