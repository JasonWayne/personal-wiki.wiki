[Mysql Join实现原理及优化](http://www.cnblogs.com/ggjucheng/archive/2012/11/15/2772148.html)

[Prepared Statement](https://dev.mysql.com/doc/refman/5.7/en/sql-syntax-prepared-statements.html)

>  MySQL 5.7 provides support for server-side prepared statements. This support takes advantage of the efficient client/server binary protocol. Using prepared statements with placeholders for parameter values has the following benefits:<br>
    - **Less overhead for parsing the statement each time it is executed**. Typically, database applications process large volumes of almost-identical statements, with only changes to literal or variable values in clauses such as WHERE for queries and deletes, SET for updates, and VALUES for inserts.<br>
    - Protection against SQL injection attacks. The parameter values can contain unescaped SQL quote and delimiter characters.

### 数据库隔离机制
http://blog.csdn.net/hustyangju/article/details/40116569  看的第一篇
https://my.oschina.net/rotiwen/blog/177786  讲的更清楚明确  
http://blog.csdn.net/JIESA/article/details/51317164  
http://www.cnblogs.com/zhoujinyi/p/3437475.html  with code explain
https://dev.mysql.com/doc/refman/5.7/en/innodb-transaction-isolation-levels.html  官方文档


[MySQL · 源码分析 · InnoDB Repeatable Read隔离级别之大不同](http://mysql.taobao.org/monthly/2017/06/07/)

## Links
[阿里数据库内核月报](http://mysql.taobao.org/monthly/)