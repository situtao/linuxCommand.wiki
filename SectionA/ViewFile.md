#  如何在 Linux 系统中查看文件

- [cat][0]
  - [可选选项][1]
  - [应用][2]
  - [有趣的应用][3]
- [more][4]
  - [基本使用][5]
  - [常用操作][6]
- [less][7]
  - [常用操作][8]
- [grep][9]
  - [可选选项][10]
- [管道符][11]

[0]:  #cat
[1]:  #%E5%8F%AF%E9%80%89%E9%80%89%E9%A1%B9
[2]:  #%E5%BA%94%E7%94%A8
[3]:  #%E6%9C%89%E8%B6%A3%E7%9A%84%E5%BA%94%E7%94%A8
[4]:  #more
[5]:  #%E5%9F%BA%E6%9C%AC%E4%BD%BF%E7%94%A8
[6]:  #%E5%8F%AF%E9%80%89%E9%80%89%E9%A1%B9-1
[7]:  #less
[8]:  #%E5%B8%B8%E7%94%A8%E6%93%8D%E4%BD%9C-1
[9]:  #grep
[10]: #%E5%8F%AF%E9%80%89%E9%80%89%E9%A1%B9-3
[11]:  #%E7%AE%A1%E9%81%93%E7%AC%A6


##  __cat__

  命令格式：

  cat __[options] [arguments]__

  ### 最喜欢 “猫星人”

  ![猫星人](https://raw.githubusercontent.com/wiki/situtao/linuxCommand/SectionA/aLITTLEcat.JPEG)

  (图片来源于百度贴吧)

  - __三大功能__:
    1.  一次显示整个文件
    2.  创建一个新文件
    3.  将多个文件合并到一个文件（涉及到 __文件重定向__ ，下回再哔)

####  可选选项：

-n 或 --number 对所有输出的内容进行行号编号

-b 或 --number-nonblank 类似 -n，只是不对空白行进行编号

-s 或 --squeeze-blank 把连续多行的空白行替换成一行空白行输出


#### 应用：
``` shell
cat -n FILENAME1 [FILENAME2 ... FILENAMEn]
cat -b FILENAME1 [FILENAME2 ... FILENAMEn]
cat -s FILENAME1 [FILENAME2 ... FILENAMEn]
```

#### 有趣的应用：
反向列示：

tac __FILENAME__

###### [返回顶部][12]
---

##  __more__

  命令格式：
  more __FILENAME__

  - __功能__：
  >类似于 cat，但 more 会一页页的显示文件内容，方便使用着逐页阅读大文件。

####  基本使用：
最基本的指令就是按着  Enter 回车键默认一行一行的往下翻或 Space 空白键去一页一页的往下翻，按 b 键选择往回（back）一页翻阅，按 q 键（quit）退出

####  可选选项：
（实用性不大，就不说了）

####  常用操作：
  - Enter 回车键
  - Space 空格键
  - Ctrl + F 组合键
  - Ctrl + B 组合键
  - v 键
  - q 键

###### [返回顶部][12]
---

##  __less__

  命令格式：
  less __FILENAME__

  - __功能__：
  >less 与 more 类似，但是使用 less 可以随意浏览文件，因为 more 只可以向下翻动文件，而 less 可以随意上下翻滚，并且 less 在查看文件之间不会加载整个文件

####  可选选项：
（实用性不大，就不说了）

####  常用操作：
  - Space 空格键
  - Enter 回车键
  - q 键
  - /STRINGS
  - ?STRINGS
  - n 键
  - N 键
  - [Page Up]
  - [Page Down]

###### [返回顶部][12]
---

##  __grep__

强大的文本搜索命令 —— Global Regular Expression Print 全局正则表达式搜索

命令格式：

grep [options] pattern __FILE|DIR__

  - __工作方式与功能__：
  >在一个或多个文件中搜索字符串模板。如果模板包括空格，则必须被引用起来，因为模板后面的所有字符串均被看作为文件名。grep 会把搜索到结果发送到标准输出，而不影响源文件

####  可选选项：

-i 忽略大小写

-R 或 -r 递归查找文件夹（目录）

-l 只列出文件内容匹配到指定样式的文件名，而忽略内容

-A n 或 --after-context n 显示匹配字符后 n 行

-B n 或 --before-context n 显示匹配字符前 n 行

-C n 或 --context n 显示匹配字符前后 n 行

-E 开启正则表达功能，相当于 egrep（涉及到 __正则表达式__ 的使用，下回有空再给大家哔哔）

###### [返回顶部][12]
---

##  __管道符__

  - __功能__：
  >管道符 "|" 将两个命令分隔开来，管道符左边的命令输出就会作为管道符右边命令的输入（操作对象）。
  >
  >聪明的你应该可以想到，如要连着使用就意味着第一个命令的输出会作为第二个命令的输入，第二个命令的输出作为第三个命令的输入，以此类推

###### [返回顶部][12]
---

[12]: #%E5%A6%82%E4%BD%95%E5%9C%A8-linux-%E7%B3%BB%E7%BB%9F%E4%B8%AD%E6%9F%A5%E7%9C%8B%E6%96%87%E4%BB%B6
