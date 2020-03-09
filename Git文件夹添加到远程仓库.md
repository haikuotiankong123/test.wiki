> 有时候我们把本机开发项目暂存在远程仓库上，我们不可能一个一个文件去添加提交吧。于是 要一次性推送整个文件夹添加仓库，并推送到github上，下面一步一步来实现

先通过git init命令把这个目录变成Git可以管理的仓库
```
git init
```

用git add .命令所有文件添加仓库
```
// 它会把所有修改的内容，添加到暂存区
git add .
```

添加后进行提交
```
git commit -m "change content"
```
-m参数后面的信息，就是此次提交的简单描述

然后再github创建一个仓库，github仓库名最好与你本地仓库名一一对应,


我们现在可以远程仓库来
```
git remote add origin git@github.com:haikuotiankong123/test.git
```

haikuotiankong123就是你的账号名称，test就是刚刚创建仓库名。origin这是git默认叫法 也可以改你想要的名称。
下一步就可以本地仓库推到远程仓库了
```
git push -u origin master
```
# git add 的使用
将文件添加到暂存区
```
git add 文件名
```

将修改的文件添加暂存区，只有修改(modifind)和新文件(new)。但不包括删除文件
```
git add .
```

git add -u参数的全写（-update）。它只监控已经被添加在暂存区的文件，并且提交修改文件到暂存区。但不提交新文件
```
git add -u
```




















