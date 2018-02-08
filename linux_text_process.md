# Linux Text Process
## cut
see https://www.computerhope.com/unix/ucut.htm  and https://shapeshed.com/unix-cut/
```
data.txt:
one	two	three	four	five
alpha	beta	gamma	delta	epsilon

cut -f 3 data.txt
three
gamma

cut -d'\t' -f 1,3 data.txt
cut -d'\t' -f 1-3 data.txt
```
## Grep

## Awk

## Sed
### 入门  
[Sed简明教程](https://coolshell.cn/articles/9104.html)  
[一篇文章学会shell工具篇之sed](http://mp.weixin.qq.com/s/-SygOgpyuLjiSQgEon46sQ)  
[看例子学sed](http://qinghua.github.io/sed/)


### 简单的Reference  
[sed单行脚本](https://github.com/lutaoact/script/blob/master/sed%E5%8D%95%E8%A1%8C%E8%84%9A%E6%9C%AC.txt)
[Sed - An Introduction and Tutorial by Bruce Barnett](http://www.grymoire.com/Unix/Sed.html#uh-62h)

### 详细的官方教程， 详细的Reference  
[https://www.gnu.org/software/sed/manual/sed.html](https://www.gnu.org/software/sed/manual/sed.html)
[Regular Expressions in sed](https://www.gnu.org/software/sed/manual/html_node/Regular-Expressions.html)





### Scenario
[找到当前目录下所有出现过某个pattern两次以上的文件](https://stackoverflow.com/questions/23961056/grep-files-containing-two-or-more-occurrence-of-a-specific-string)

```
grep -r -o -c "pattern" ./* | awk -F: {if ($2 > 1) {print $1}}'
```