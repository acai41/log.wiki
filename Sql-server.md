1.查看数据库
Select name, database_id, create_date  from sys.databases;
2.查看数据表
select name from sysobjects where xtype='u';
select * from ods.bods.TEST;
3.正确认识SQL Server的字符集
服务器级别 =>instances 
db库级别 =>databases 
表列级别 =>columns
SQL Server默认情况下对Collation继承的方式。
--查询当前SQL Server服务器的排序规则
SELECT SERVERPROPERTY(N'Collation')
结果是：SQL_Latin1_General_CP1_CI_AS


查询服务器下所有数据库各自使用的字符集
SELECT name,collation_name FROM sys.databases;
结果是：
name	collation_name
master	SQL_Latin1_General_CP1_CI_AS
tempdb	SQL_Latin1_General_CP1_CI_AS
model	SQL_Latin1_General_CP1_CI_AS
msdb	SQL_Latin1_General_CP1_CI_AS
ReportServer$BI	Latin1_General_CI_AS_KS_WS
ReportServer$BITempDB	Latin1_General_CI_AS_KS_WS
ODS	SQL_Latin1_General_CP1_CI_AS
DWH	SQL_Latin1_General_CP1_CI_AS
SSISDB	SQL_Latin1_General_CP1_CI_AS

DWH是数据库，dbo是容器，ods_d_po_hdr是表

SELECT COLLATIONPROPERTY('Chinese_PRC_Stroke_CI_AI_KS_WS', 'CodePage')

USE AdventureWorks2012;  
GO  
EXEC sp_help 'Person.Person';  
GO  