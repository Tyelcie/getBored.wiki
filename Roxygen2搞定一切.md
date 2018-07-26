### 2018.06.27

所以其实是不用写.Rd的啊！只要在函数文件里写好#'里的各项，然后在console运行：

`roxygen2::roxygenise()`

就好了……就会自动生成`NAMESPACE`，包括我昨天在[httr](https://github.com/r-lib/httr/tree/master/R)看到的那句话，“不要手动写”……

还会自动生成各个`.Rd`. 好蛋疼。

然后么，以后都不用再碰`.Rd`了，手贱自己修改了的话，`roxygen2`就不认了，不会再为你自动更新一个“不纯粹”的文件，真挑啊。

最后稍微记一下`@importFrom`的写法。原来应该是

`@importFrom data.table transpose`

包和函数之间不用加任何标点。而且后边还可以再接上其他函数。

另外，`@example` 貌似只能写一行，多一行就要用会被提示用`@examples`

### 2018.07.25

最后一定要加一句

`@export`

才能导到`NAMESPACE`里

### 2018.07.06

如果有要导入多个包，就是

`@import pkg1 pkg2`