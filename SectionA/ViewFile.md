#  查看文件

- cat

  命令格式：

  cat __[options] [arguments]__

  ### 最喜欢 “猫星人”

  ![猫星人](https://raw.githubusercontent.com/wiki/situtao/linuxCommand/SectionA/aLITTLEcat.JPEG)

  (图片来源于百度贴吧)

  - 三大功能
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
