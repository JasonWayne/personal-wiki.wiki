
change file delimiter by awk
利用awk改变文件分隔符
awk ' BEGIN { FS="\t" ; OFS="\001" }; /.*/ { $1=$1; print $0}' filter2.txt > out.txt
简单方式：
awk ‘$1=$1’ FS=“\t” OFS=“\001” file
这里的$1=$1就是运算一下，以使新的分隔符生效


# 统计所有不等于0.0的feature总数
awk '$0!="0.0" {wc = wc + 1} END{ print wc}' < weights.txt > test.txt
