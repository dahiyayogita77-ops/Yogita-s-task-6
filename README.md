mysql>
mysql> CREATE TABLE online_sales (
    ->     order_id INT PRIMARY KEY,
    ->     order_date DATE NOT NULL,
    ->     amount DECIMAL(10,2) NOT NULL,
    ->     product_id INT NOT NULL
    -> );
Query OK, 0 rows affected (0.03 sec)

mysql>
mysql> -- Step 4: Insert Sample Data
mysql> INSERT INTO online_sales (order_id, order_date, amount, product_id) VALUES
    -> (1, '2023-01-05', 250.00, 101),
    -> (2, '2023-01-12', 400.00, 102),
    -> (3, '2023-01-20', 150.00, 103),
    -> (4, '2023-02-03', 300.00, 104),
    -> (5, '2023-02-15', 450.00, 105),
    -> (6, '2023-02-28', 220.00, 106),
    -> (7, '2023-03-02', 600.00, 107),
    -> (8, '2023-03-10', 200.00, 108),
    -> (9, '2023-03-25', 320.00, 109),
    -> (10, '2023-04-01', 150.00, 110),
    -> (11, '2023-04-14', 500.00, 111),
    -> (12, '2023-04-27', 700.00, 112),
    -> (13, '2023-05-03', 1000.00, 113),
    -> (14, '2023-05-18', 350.00, 114),
    -> (15, '2023-05-30', 420.00, 115),
    -> (16, '2023-06-05', 280.00, 116),
    -> (17, '2023-06-19', 640.00, 117),
    -> (18, '2023-06-28', 310.00, 118),
    -> (19, '2023-07-07', 520.00, 119),
    -> (20, '2023-07-20', 890.00, 120),
    -> (21, '2023-08-02', 760.00, 121),
    -> (22, '2023-08-15', 430.00, 122),
    -> (23, '2023-08-29', 680.00, 123),
    -> (24, '2023-09-04', 250.00, 124),
    -> (25, '2023-09-11', 570.00, 125),
    -> (26, '2023-09-22', 920.00, 126),
    -> (27, '2023-10-06', 1100.00, 127),
    -> (28, '2023-10-18', 460.00, 128),
    -> (29, '2023-10-30', 790.00, 129),
    -> (30, '2023-11-05', 330.00, 130),
    -> (31, '2023-11-17', 880.00, 131),
    -> (32, '2023-11-28', 540.00, 132),
    -> (33, '2023-12-08', 710.00, 133),
    -> (34, '2023-12-20', 960.00, 134),
    -> (35, '2023-12-29', 1250.00, 135);
Query OK, 35 rows affected (0.02 sec)
Records: 35  Duplicates: 0  Warnings: 0

mysql>
mysql> -- ✅ Dataset Ready
mysql> show table
    -> );
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near ')' at line 2
mysql> SELECT
    ->     EXTRACT(YEAR FROM order_date) AS year,
    ->     EXTRACT(MONTH FROM order_date) AS month,
    ->     SUM(amount) AS total_revenue,
    ->     COUNT(DISTINCT order_id) AS total_orders
    -> FROM online_sales
    -> GROUP BY year, month
    -> ORDER BY year, month;
+------+-------+---------------+--------------+
| year | month | total_revenue | total_orders |
+------+-------+---------------+--------------+
| 2023 |     1 |        800.00 |            3 |
| 2023 |     2 |        970.00 |            3 |
| 2023 |     3 |       1120.00 |            3 |
| 2023 |     4 |       1350.00 |            3 |
| 2023 |     5 |       1770.00 |            3 |
| 2023 |     6 |       1230.00 |            3 |
| 2023 |     7 |       1410.00 |            2 |
| 2023 |     8 |       1870.00 |            3 |
| 2023 |     9 |       1740.00 |            3 |
| 2023 |    10 |       2350.00 |            3 |
| 2023 |    11 |       1750.00 |            3 |
| 2023 |    12 |       2920.00 |            3 |
+------+-------+---------------+--------------+
12 rows in set (0.01 sec)

mysql> SELECT
    ->     EXTRACT(YEAR FROM order_date) AS year,
    ->     EXTRACT(MONTH FROM order_date) AS month,
    ->     SUM(amount) AS total_revenue,
    ->     COUNT(DISTINCT order_id) AS total_orders
    -> FROM online_sales
    -> GROUP BY year, month
    -> ORDER BY year, month;
+------+-------+---------------+--------------+
| year | month | total_revenue | total_orders |
+------+-------+---------------+--------------+
| 2023 |     1 |        800.00 |            3 |
| 2023 |     2 |        970.00 |            3 |
| 2023 |     3 |       1120.00 |            3 |
| 2023 |     4 |       1350.00 |            3 |
| 2023 |     5 |       1770.00 |            3 |
| 2023 |     6 |       1230.00 |            3 |
| 2023 |     7 |       1410.00 |            2 |
| 2023 |     8 |       1870.00 |            3 |
| 2023 |     9 |       1740.00 |            3 |
| 2023 |    10 |       2350.00 |            3 |
| 2023 |    11 |       1750.00 |            3 |
| 2023 |    12 |       2920.00 |            3 |
+------+-------+---------------+--------------+
12 rows in set (0.00 sec)

mysql> SELECT
    ->     EXTRACT(YEAR FROM order_date) AS year,
    ->     EXTRACT(MONTH FROM order_date) AS month,
    ->     SUM(amount) AS total_revenue
    -> FROM online_sales
    -> GROUP BY year, month
    -> ORDER BY total_revenue DESC
    -> LIMIT 3;
+------+-------+---------------+
| year | month | total_revenue |
+------+-------+---------------+
| 2023 |    12 |       2920.00 |
| 2023 |    10 |       2350.00 |
| 2023 |     8 |       1870.00 |
+------+-------+---------------+
3 rows in set (0.00 sec)

mysql>
