### sefd


#### Tips
[Is there any difference between GROUP BY and DISTINCT](http://stackoverflow.com/questions/164319/is-there-any-difference-between-group-by-and-distinct#164323)

#### Material
[Learn SQL the hard way](http://sql.learncodethehardway.org)


##### group by 以后按照某种顺序排序后输出第一个
http://dba.stackexchange.com/questions/6368/how-to-select-the-first-row-of-each-group
思路：
利用开窗函数配合row number，然后where row number ＝ 1
```sql
select *
from (
    select xx, xxx, row_number() over (partition by id order by time desc) as row_number
    from xxx
    where dt = xxx
    )
where row_number = 1
```



