Back to [[Home|Home]]
***

- This will delete all your tables with the relations

- Simply execute one of the two lines`twice` in SQL Management Studio & refresh your database

`EXEC sp_msforeachtable "ALTER TABLE ? NOCHECK CONSTRAINT all"`

`EXEC sp_MSforeachtable @command1 = "DROP TABLE ?"`