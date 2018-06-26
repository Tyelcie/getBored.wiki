Welcome to the getBored wiki!

# 怎么个坑爹法

1）函数不配套，想到什么就写什么，没有体系，纯当练习。主要是其他包用不顺，又暂时找不到满意的解决方案时，会尝试自己做一个。
2）笔记也是想起什么记什么，自己遇到过哪些坎。并不是教程。当然说不定将来会整理好。

#### 一个例子：骰子

`dice(Points = c('洗碗','拖地','写作业')) # 当我不知道要干嘛时`

`dice(c('牛排','炸鸡')) # 当我不知道要吃啥时`

所以你知道这个包为啥叫getBored了吧。

#### 下面开始做笔记

## Namespace（中文叫啥？名字空间？）

照我理解是指一个函数的名字就是一个namespace吧。

R文件夹中，每个R文件只写一个函数。

每个函数，也对应一个man文件夹中的Rd文件。

建Rd文件的时候其实有系统模版的。

但是根目录下的NAMESPACE文件我还没认真写过。看了httr包，说是用roxygen2生成，不要手动编写。但是今天还没学会怎么手动生成。

## 依赖包

其实dependency和imports是有区别的吧？imports中文又叫啥呢？

我想今晚我弄的是imports。

`trans()`要用到`data.table::transpose()`。

查[stack overflow](https://stackoverflow.com/questions/22565024/how-to-properly-include-dependencies-in-r-package)，说，有imports的时候，在Description文件里要写上：
> Imports: ggplot2, pkg1, pkg2

在NAMESPACE文件中要有：
> imports(data.table)

或者为了避免namespace冲突，可写成
> importsFrom(data.table,transpose)

但由于刚才说的，NAMESPACE文件说是要由roxygen2生成，我又暂时不会，纠结了一会我决定还是手写。

另外，答主还说可以通过@import或@importFrom标签用roxygen2来管理，但我暂时还没找到例子。

**所以下一步工作就是了解roxygen2呗。**

不过就今晚这两步工作（description、namespace手动添加），已经可以让我顺利使用trans()而不需要另外载入data.table了。

2018.06.26