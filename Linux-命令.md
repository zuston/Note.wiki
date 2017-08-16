# awk
### 统计文本中不重复的单词
`awk '!($0 in a){a[$0];print}'`

### 计算文本行数
`awk 'END{print NR}'`

### 计算文本中单词数目
_**test.txt**_  
aaa 1  
bbb 2  
aaa 3  
shacha 3  

`cat test.txt | awk '{a[$1]+=$2}END{for(i in a)print i,a[i]}'`  

_**test.txt**_  
aaa   
bbb    
aaa    
shacha
zuston  

`awk '{a[$0]+=1}END{for(i in a)print i,a[i]}'`
  
# sort
`sort -nrk 2 -t: test.txt`  

-n  是按照数字大小排序  
-r  以相反顺序
-k  指定需要排序的栏位
-t  指定栏位的分隔符为冒号  

# 根据进程名 kill
`ps -ef | grep materialSpringBoot | grep -v grep | awk '{print $2}' | xargs kill `  
`ps -ef | grep materialSpringBoot | grep -v grep | awk '{print $2}' | xargs -I {} kill {} `


# sed
替换每一行加尾部  
`cat a.txt | sed 's/^.*$/& hello/g' > b.txt` 


# grep 
`echo hello 192.168.1.1 | grep -E -o "([1-9]+\.)"`  
输出 : 192.168.1.1  

***

`grep -v grep`  
不选择 grep  

