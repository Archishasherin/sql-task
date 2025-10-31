 create database ecommerce1;
Query OK, 1 row affected (0.06 sec)

mysql> use ecommerce1;
Database changed
mysql> create table customerr(
    -> cust_id int auto_increment primary key,
    -> cust_name varchar(60) not null,
    -> email varchar(100) unique not null,
    -> address varchar(200));
Query OK, 0 rows affected (0.15 sec)

mysql> create table orderss(
    -> order_id int auto_increment primary key,
    -> customer_id int,
    -> order_date date,
    -> total_amount decimal(10,2),
    -> foreign key (customer_id) references customerr(id));
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'id' for constraint 'orderss_ibfk_1' in the referenced table 'customerr'
mysql> create table orderss(
    -> order_id int auto_increment primary key,
    -> customer_id int,
    -> order_date date,
    -> total_amount decimal(10,2),
    -> foreign key (customer_id) references customerr(cust_id));
Query OK, 0 rows affected (0.07 sec)

mysql> create table productss(
    -> pro_id int auto_increment primary key,
    -> pro_name varchar(70),
    -> pro_price decimal(10,2),
    -> description text);
Query OK, 0 rows affected (0.06 sec)

mysql> insert into customerr(cust_id,cust_name,email,address) values
    -> (101,'angel','angel@gmail.com','newyork'),
    -> (102,'john','john@gmail.com',''california'),
    '> (103,'emma','emma@gmail.com','germany'),
    '> (104,'olivia','olivia@gmail.com','florida');
    '> );
    '>
    '> ^C
mysql> insert into customerr values(101,'angel','angel@gmail.com','newyork');
Query OK, 1 row affected (0.03 sec)

mysql> insert into customerr values(102,'john','john@gmail.com','california');
Query OK, 1 row affected (0.02 sec)

mysql> insert into customerr values(103,'emma','emma@gmail.com','germany');
Query OK, 1 row affected (0.01 sec)

mysql> insert into customerr values(104,'olivia','olivia@gmail.com','florida');
Query OK, 1 row affected (0.02 sec)

mysql> insert into customerr values(105,'sherin','sherin@gmail.com','london');
Query OK, 1 row affected (0.02 sec)

mysql> select*from customerr;
+---------+-----------+------------------+------------+
| cust_id | cust_name | email            | address    |
+---------+-----------+------------------+------------+
|     101 | angel     | angel@gmail.com  | newyork    |
|     102 | john      | john@gmail.com   | california |
|     103 | emma      | emma@gmail.com   | germany    |
|     104 | olivia    | olivia@gmail.com | florida    |
|     105 | sherin    | sherin@gmail.com | london     |
+---------+-----------+------------------+------------+
5 rows in set (0.00 sec)

mysql> desc orderss;
+--------------+---------------+------+-----+---------+----------------+
| Field        | Type          | Null | Key | Default | Extra          |
+--------------+---------------+------+-----+---------+----------------+
| order_id     | int           | NO   | PRI | NULL    | auto_increment |
| customer_id  | int           | YES  | MUL | NULL    |                |
| order_date   | date          | YES  |     | NULL    |                |
| total_amount | decimal(10,2) | YES  |     | NULL    |                |
+--------------+---------------+------+-----+---------+----------------+
4 rows in set (0.03 sec)

mysql> insert into orderss values(351,101,curdate()-interval 10 day,120.00);
Query OK, 1 row affected (0.03 sec)

mysql> insert into orderss values(352,102,curdate()-interval 40 day,90.00);
Query OK, 1 row affected (0.02 sec)

mysql> insert into orderss values(353,103,curdate()-interval 5 day,180.00);
Query OK, 1 row affected (0.02 sec)

mysql> insert into orderss values(354,104,curdate()-interval 25 day,75.00);
Query OK, 1 row affected (0.02 sec)

mysql> insert into orderss values(355,105,curdate()-interval 2 day,210.00);
Query OK, 1 row affected (0.01 sec)

mysql> insert into orderss values(351,101,curdate()-interval 20 day,310.00);
ERROR 1062 (23000): Duplicate entry '351' for key 'orderss.PRIMARY'
mysql> select*from orderss;
+----------+-------------+------------+--------------+
| order_id | customer_id | order_date | total_amount |
+----------+-------------+------------+--------------+
|      351 |         101 | 2025-10-21 |       120.00 |
|      352 |         102 | 2025-09-21 |        90.00 |
|      353 |         103 | 2025-10-26 |       180.00 |
|      354 |         104 | 2025-10-06 |        75.00 |
|      355 |         105 | 2025-10-29 |       210.00 |
+----------+-------------+------------+--------------+
5 rows in set (0.01 sec)

mysql> desc productss;
+-------------+---------------+------+-----+---------+----------------+
| Field       | Type          | Null | Key | Default | Extra          |
+-------------+---------------+------+-----+---------+----------------+
| pro_id      | int           | NO   | PRI | NULL    | auto_increment |
| pro_name    | varchar(70)   | YES  |     | NULL    |                |
| pro_price   | decimal(10,2) | YES  |     | NULL    |                |
| description | text          | YES  |     | NULL    |                |
+-------------+---------------+------+-----+---------+----------------+
4 rows in set (0.01 sec)

mysql> insert into productss values(001,product A,50.00,'high quality product A');
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'A,50.00,'high quality product A')' at line 1
mysql> insert into productss values(001,product A,50.00,'highquality');
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'A,50.00,'highquality')' at line 1
mysql>
mysql> insert into productss values(001,'product A',50.00,'highquality');
Query OK, 1 row affected (0.02 sec)

mysql> insert into productss values(002,'product B',75.00,'standard product');
Query OK, 1 row affected (0.02 sec)

mysql> insert into productss values(003,'product B',40.00,'affordable product');
Query OK, 1 row affected (0.01 sec)

mysql> insert into productss values(004,'product c',90.00,'premium product');
Query OK, 1 row affected (0.02 sec)

mysql> insert into productss values(005,'product D',120.00,'goodquality');
Query OK, 1 row affected (0.02 sec)

mysql> select*from productss;
+--------+-----------+-----------+--------------------+
| pro_id | pro_name  | pro_price | description        |
+--------+-----------+-----------+--------------------+
|      1 | product A |     50.00 | highquality        |
|      2 | product B |     75.00 | standard product   |
|      3 | product B |     40.00 | affordable product |
|      4 | product c |     90.00 | premium product    |
|      5 | product D |    120.00 | goodquality        |
+--------+-----------+-----------+--------------------+
5 rows in set (0.00 sec)

mysql> update products set name='product E' where name='product B';
ERROR 1146 (42S02): Table 'ecommerce1.products' doesn't exist
mysql> update productss set name='product E' where name='product B';
ERROR 1054 (42S22): Unknown column 'name' in 'where clause'
mysql> update productss set pro_name='product E' where pro_name='product B';
Query OK, 2 rows affected (0.02 sec)
Rows matched: 2  Changed: 2  Warnings: 0

mysql> select*from productss;
+--------+-----------+-----------+--------------------+
| pro_id | pro_name  | pro_price | description        |
+--------+-----------+-----------+--------------------+
|      1 | product A |     50.00 | highquality        |
|      2 | product E |     75.00 | standard product   |
|      3 | product E |     40.00 | affordable product |
|      4 | product c |     90.00 | premium product    |
|      5 | product D |    120.00 | goodquality        |
+--------+-----------+-----------+--------------------+
5 rows in set (0.00 sec)

mysql> delete from productss where pro_id = 2;
Query OK, 1 row affected (0.01 sec)

mysql> select * from productss;
+--------+-----------+-----------+--------------------+
| pro_id | pro_name  | pro_price | description        |
+--------+-----------+-----------+--------------------+
|      1 | product A |     50.00 | highquality        |
|      3 | product E |     40.00 | affordable product |
|      4 | product c |     90.00 | premium product    |
|      5 | product D |    120.00 | goodquality        |
+--------+-----------+-----------+--------------------+
4 rows in set (0.00 sec)

mysql> insert into productss values(002,'product B',75.00,'standard product');
Query OK, 1 row affected (0.02 sec)

mysql> select * from productss;
+--------+-----------+-----------+--------------------+
| pro_id | pro_name  | pro_price | description        |
+--------+-----------+-----------+--------------------+
|      1 | product A |     50.00 | highquality        |
|      2 | product B |     75.00 | standard product   |
|      3 | product E |     40.00 | affordable product |
|      4 | product c |     90.00 | premium product    |
|      5 | product D |    120.00 | goodquality        |
+--------+-----------+-----------+--------------------+
5 rows in set (0.00 sec)

mysql> select * from customerr;
+---------+-----------+------------------+------------+
| cust_id | cust_name | email            | address    |
+---------+-----------+------------------+------------+
|     101 | angel     | angel@gmail.com  | newyork    |
|     102 | john      | john@gmail.com   | california |
|     103 | emma      | emma@gmail.com   | germany    |
|     104 | olivia    | olivia@gmail.com | florida    |
|     105 | sherin    | sherin@gmail.com | london     |
+---------+-----------+------------------+------------+
5 rows in set (0.00 sec)

mysql> select * from orderss;
+----------+-------------+------------+--------------+
| order_id | customer_id | order_date | total_amount |
+----------+-------------+------------+--------------+
|      351 |         101 | 2025-10-21 |       120.00 |
|      352 |         102 | 2025-09-21 |        90.00 |
|      353 |         103 | 2025-10-26 |       180.00 |
|      354 |         104 | 2025-10-06 |        75.00 |
|      355 |         105 | 2025-10-29 |       210.00 |
+----------+-------------+------------+--------------+
5 rows in set (0.00 sec)

mysql> select distinct c.cust_name,c.email from customerr c join orderss o ON c.cust_id=o.customer_id where o.order_date>=curdate()-interval 30 day;
+-----------+------------------+
| cust_name | email            |
+-----------+------------------+
| angel     | angel@gmail.com  |
| emma      | emma@gmail.com   |
| olivia    | olivia@gmail.com |
| sherin    | sherin@gmail.com |
+-----------+------------------+
4 rows in set (0.02 sec)

mysql> select c.cust_name,
    -> sum(o.total_amount) as total_amount_spent from customer c join orderss o ON c.cust_id=o.customer_id group by c.cust_name;
ERROR 1146 (42S02): Table 'ecommerce1.customer' doesn't exist
mysql> sum(o.total_amount) as total_amount_spent from customerr c join orderss o ON c.cust_id=o.customer_id group by c.cust_name;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'sum(o.total_amount) as total_amount_spent from customerr c join orderss o ON c.c' at line 1
mysql> select c.cust_name,
    -> SUM(o.total_amount) AS
    -> total_amount_spent
    -> from customerr c
    -> join orderss o ON c.cust_id = o.customer_id group by c.cust_name;
+-----------+--------------------+
| cust_name | total_amount_spent |
+-----------+--------------------+
| angel     |             120.00 |
| john      |              90.00 |
| emma      |             180.00 |
| olivia    |              75.00 |
| sherin    |             210.00 |
+-----------+--------------------+
5 rows in set (0.00 sec)

mysql> update productss
    -> set pro_price =45.00
    -> where pro_name ='product C';
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

mysql> select * from productss;
+--------+-----------+-----------+--------------------+
| pro_id | pro_name  | pro_price | description        |
+--------+-----------+-----------+--------------------+
|      1 | product A |     50.00 | highquality        |
|      2 | product B |     75.00 | standard product   |
|      3 | product E |     40.00 | affordable product |
|      4 | product c |     45.00 | premium product    |
|      5 | product D |    120.00 | goodquality        |
+--------+-----------+-----------+--------------------+
5 rows in set (0.00 sec)

mysql> alter table productss
    -> add column discount decimal(5,2) default 0;
Query OK, 0 rows affected (0.05 sec)
Records: 0  Duplicates: 0  Warnings: 0

mysql> select * from productss;
+--------+-----------+-----------+--------------------+----------+
| pro_id | pro_name  | pro_price | description        | discount |
+--------+-----------+-----------+--------------------+----------+
|      1 | product A |     50.00 | highquality        |     0.00 |
|      2 | product B |     75.00 | standard product   |     0.00 |
|      3 | product E |     40.00 | affordable product |     0.00 |
|      4 | product c |     45.00 | premium product    |     0.00 |
|      5 | product D |    120.00 | goodquality        |     0.00 |
+--------+-----------+-----------+--------------------+----------+
5 rows in set (0.00 sec)

mysql> select pro_name , pro_price from productss order by pro_price desc limit 3;
+-----------+-----------+
| pro_name  | pro_price |
+-----------+-----------+
| product D |    120.00 |
| product B |     75.00 |
| product A |     50.00 |
+-----------+-----------+
3 rows in set (0.00 sec)

mysql> select distinct c.cust_name from customerr c
    -> join orderss o ON c.cust_id=o.customer_id where o.total_amount is not null;
+-----------+
| cust_name |
+-----------+
| angel     |
| john      |
| emma      |
| olivia    |
| sherin    |
+-----------+
5 rows in set (0.00 sec)

mysql> select c.cust_name,o.order_date,o.total_amount from customerr c
    -> join orderss o ON c.cust_id=o.customer_id;
+-----------+------------+--------------+
| cust_name | order_date | total_amount |
+-----------+------------+--------------+
| angel     | 2025-10-21 |       120.00 |
| john      | 2025-09-21 |        90.00 |
| emma      | 2025-10-26 |       180.00 |
| olivia    | 2025-10-06 |        75.00 |
| sherin    | 2025-10-29 |       210.00 |
+-----------+------------+--------------+
5 rows in set (0.00 sec)

mysql> select * from orderss where total_amount >150.00;
+----------+-------------+------------+--------------+
| order_id | customer_id | order_date | total_amount |
+----------+-------------+------------+--------------+
|      353 |         103 | 2025-10-26 |       180.00 |
|      355 |         105 | 2025-10-29 |       210.00 |
+----------+-------------+------------+--------------+
2 rows in set (0.00 sec)

mysql> create table order_items(
    -> item_id int auto_increment primary key,
    -> order_id int,
    -> product_id int,
    -> quantity int default 1,
    -> foreign key(order_id)references orderss(order_id),
    -> foreign key(product_id)references productss(pro_id));
Query OK, 0 rows affected (0.07 sec)

mysql> desc order_items;
+------------+------+------+-----+---------+----------------+
| Field      | Type | Null | Key | Default | Extra          |
+------------+------+------+-----+---------+----------------+
| item_id    | int  | NO   | PRI | NULL    | auto_increment |
| order_id   | int  | YES  | MUL | NULL    |                |
| product_id | int  | YES  | MUL | NULL    |                |
| quantity   | int  | YES  |     | 1       |                |
+------------+------+------+-----+---------+----------------+
4 rows in set (0.01 sec)

mysql> select AVG(total_amount) AS average_order_total from orderss;
+---------------------+
| average_order_total |
+---------------------+
|          135.000000 |
+---------------------+
1 row in set (0.02 sec)

mysql> commit;
Query OK, 0 rows affected (0.00 sec)

mysql> exit
Bye

C:\Users\admin>notepad tast1_queries.sql
