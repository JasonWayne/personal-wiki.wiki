# Linux Text Process
## Grep

## Awk

## Sed

## Scenario
[找到当前目录下所有出现过某个pattern两次以上的文件](https://stackoverflow.com/questions/23961056/grep-files-containing-two-or-more-occurrence-of-a-specific-string)

```
grep -r -o -c "pattern" ./* | awk -F: {if ($2 > 1) {print $1}}'
```