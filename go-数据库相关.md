# go和mysql
最开始是想自己实现一套数据库的driver及相关操作，结果发现go 只提供了一套数据库相关的标准接口基本没有实现，要对不同类型的数据库操作需要实现go的标准接口，工作量有点大，初学试试水。
##步骤
1 安装mysql，创建测试db及可供使用table，   
2 go get github.com/go-sql-driver/mysql 可能会出现被墙的情况，多试几次    
3 编写测试代码，记得导入github.com/go-sql-driver/mysql包   