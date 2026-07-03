--DATABASE============================
CREATE DATABASE SalesAnalyticsDB;
USE SalesAnalyticsDB;

--TABLE===========================================
CREATE TABLE Sales (
    OrderID INT PRIMARY KEY,
    OrderDate DATE,
    CustomerID VARCHAR(10),
    CustomerName VARCHAR(50),
    ProductID VARCHAR(10),
    ProductName VARCHAR(50),
    Category VARCHAR(30),
    Region VARCHAR(30),
    SalesPerson VARCHAR(50),
    Quantity INT,
    UnitPrice DECIMAL(10,2),
    Discount DECIMAL(10,2),
    SalesAmount DECIMAL(10,2),
    Profit DECIMAL(10,2),
    PaymentMode VARCHAR(20)
);
--DATA INSERTION======================
SELECT * FROM Sales;
INSERT INTO Sales
(OrderID, OrderDate, CustomerID, CustomerName, ProductID, ProductName, Category, Region, SalesPerson, Quantity, UnitPrice, Discount, SalesAmount, Profit, PaymentMode)
VALUES
(1001,'2026-01-05','C101','Arun','P101','Laptop','Electronics','Chennai','Rahul',2,55000,5000,105000,18000,'UPI'),
(1002,'2026-01-06','C102','Priya','P102','Mobile','Electronics','Coimbatore','Karthik',3,25000,2000,73000,12000,'Card'),
(1003,'2026-01-07','C103','Ravi','P103','Keyboard','Accessories','Madurai','Rahul',5,1500,100,7400,2000,'Cash'),
(1004,'2026-01-08','C104','Divya','P104','Mouse','Accessories','Salem','Meena',8,700,50,5550,1400,'UPI'),
(1005,'2026-01-09','C105','Kiran','P105','Monitor','Electronics','Trichy','Suresh',2,12000,500,23500,5000,'Card'),
(1006,'2026-01-10','C106','Anitha','P106','Printer','Electronics','Chennai','Rahul',1,15000,1000,14000,3000,'Cash'),
(1007,'2026-01-11','C107','Vijay','P107','Chair','Furniture','Madurai','Meena',4,3500,500,13500,4000,'UPI'),
(1008,'2026-01-12','C108','Sneha','P108','Table','Furniture','Coimbatore','Suresh',2,6500,500,12500,3000,'Card'),
(1009,'2026-01-13','C109','Ajay','P109','Headphones','Accessories','Salem','Rahul',6,2500,300,14700,3500,'Cash'),
(1010,'2026-01-14','C110','Nisha','P110','Camera','Electronics','Chennai','Karthik',1,45000,5000,40000,9000,'UPI'),

(1011,'2026-01-15','C111','Hari','P101','Laptop','Electronics','Madurai','Rahul',1,55000,3000,52000,10000,'Card'),
(1012,'2026-01-16','C112','Pooja','P102','Mobile','Electronics','Trichy','Meena',2,25000,1000,49000,8000,'UPI'),
(1013,'2026-01-17','C113','Sathish','P103','Keyboard','Accessories','Salem','Rahul',3,1500,0,4500,1200,'Cash'),
(1014,'2026-01-18','C114','Keerthi','P104','Mouse','Accessories','Chennai','Suresh',10,700,200,6800,1800,'UPI'),
(1015,'2026-01-19','C115','Ramesh','P105','Monitor','Electronics','Coimbatore','Rahul',1,12000,500,11500,2500,'Card'),
(1016,'2026-01-20','C116','Lakshmi','P106','Printer','Electronics','Madurai','Meena',2,15000,1500,28500,6000,'Cash'),
(1017,'2026-01-21','C117','Manoj','P107','Chair','Furniture','Trichy','Suresh',5,3500,500,17000,4500,'UPI'),
(1018,'2026-01-22','C118','Deepa','P108','Table','Furniture','Salem','Rahul',1,6500,0,6500,1500,'Card'),
(1019,'2026-01-23','C119','Ganesh','P109','Headphones','Accessories','Chennai','Karthik',4,2500,200,9800,2500,'Cash'),
(1020,'2026-01-24','C120','Asha','P110','Camera','Electronics','Coimbatore','Rahul',2,45000,3000,87000,18000,'UPI'),

(1021,'2026-01-25','C121','Rohit','P101','Laptop','Electronics','Salem','Meena',1,55000,2000,53000,9500,'Card'),
(1022,'2026-01-26','C122','Swathi','P102','Mobile','Electronics','Madurai','Rahul',4,25000,4000,96000,16000,'UPI'),
(1023,'2026-01-27','C123','Kavya','P103','Keyboard','Accessories','Chennai','Karthik',6,1500,300,8700,2200,'Cash'),
(1024,'2026-01-28','C124','Bala','P104','Mouse','Accessories','Trichy','Rahul',5,700,100,3400,900,'Card'),
(1025,'2026-01-29','C125','Saranya','P105','Monitor','Electronics','Coimbatore','Suresh',3,12000,1000,35000,7000,'UPI'),
(1026,'2026-01-30','C126','Dinesh','P106','Printer','Electronics','Chennai','Rahul',2,15000,500,29500,6500,'Cash'),
(1027,'2026-01-31','C127','Megha','P107','Chair','Furniture','Madurai','Meena',3,3500,300,10200,2500,'Card'),
(1028,'2026-02-01','C128','Kumar','P108','Table','Furniture','Salem','Rahul',2,6500,500,12500,3000,'UPI'),
(1029,'2026-02-02','C129','Anu','P109','Headphones','Accessories','Trichy','Karthik',5,2500,500,12000,2800,'Cash'),
(1030,'2026-02-03','C130','Vimal','P110','Camera','Electronics','Chennai','Rahul',1,45000,2000,43000,8500,'Card');




--Perform SQL Analysis===============
SELECT SUM(SalesAmount) AS TotalSales
FROM Sales;

SELECT SUM(Profit) AS TotalProfit
FROM Sales;

SELECT COUNT(*) AS TotalOrders
FROM Sales;

SELECT AVG(SalesAmount) AS AverageOrderValue
FROM Sales;

SELECT
Region,
SUM(SalesAmount) AS Sales
FROM Sales
GROUP BY Region
ORDER BY Sales DESC;

SELECT
Category,
SUM(SalesAmount) AS Sales
FROM Sales
GROUP BY Category;


SELECT
SalesPerson,
SUM(SalesAmount) AS TotalSales
FROM Sales
GROUP BY SalesPerson
ORDER BY TotalSales DESC;


SELECT TOP 5
CustomerName,
SUM(SalesAmount) AS TotalPurchase
FROM Sales
GROUP BY CustomerName
ORDER BY TotalPurchase DESC;


SELECT
ProductName,
SUM(Quantity) AS QuantitySold
FROM Sales
GROUP BY ProductName
ORDER BY QuantitySold DESC;

SELECT
DATENAME(MONTH, OrderDate) AS Month,
SUM(SalesAmount) AS Sales
FROM Sales
GROUP BY DATENAME(MONTH, OrderDate),
MONTH(OrderDate)
ORDER BY MONTH(OrderDate);


SELECT
PaymentMode,
COUNT(*) AS Orders
FROM Sales
GROUP BY PaymentMode;



