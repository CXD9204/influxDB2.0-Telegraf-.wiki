参考网址:https://learnku.com/docs/go-database-sql/modifying/9478

打开数据库

DB,err:=sql.Open("mysql",驱动连接)

返回的DB对象内部封装数据库连接池,且Open函数只需要调用一次

### 普通DB函数

DB.Exec():执行不返回行的SQL语句(insert delete  update)

DB.QueryRow():最多返回一条数据集  调用Close()函数后 连接返回数据池

DB.Query():用于检索数据集,便利数据集 需要使用Next和Scan俩个函数,  Scan()方法调用之后把连接释放回到连接池。

### 预处理

DB.prepare():预处理 返回一个Stmt对象,然后Stmt对象可以执行Exec,Query,QueryRow等操作,在MYSQL中使用?作为占位符,PG:$N,Oracle :param1

### 事务

db.Begin(),返回一个Tx对象,TX和指定的连接绑定在一起了。

Tx.Exec()执行事务操作;一旦事务提交（tx.Commit()）或者回滚（tx.Rollback()），该事务绑定的连接就还给DB的连接池。

Tx 也可以进行预处理操作,调用tx.Prepare(sql)  返回stmt,err俩个对象

