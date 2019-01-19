# 1. 编码问题
读进IDE用decode(‘utf-8’),写出去用encode(‘utf-8’)
1. 文本总是unicode,由str类型表示；二进制数据由bytes类型表示
1. 文件编码：<br>
Python 3的字符是以bytes形式存储，也就是说如果要将字符写入硬盘，就必须对字符进行encode<br>

   将str写入文件: 
- 如果以‘w’模式写入，则要求写入的内容必须是str类型<br>
`open(filename,’w’,encoding=’utf-8’)`
- 如果以‘wb’形式写入，则要求写入的内容必须是bytes类型。<br>
`f=open(filename,'wb')`<br>
`f.write(text.encode())` #将str类型的text编码成bytes类型，才能完美写入
3. 网络编码
网页编码和文件编码方法差不多，如下urlopen下载下来的网页read()且用decoding(‘utf-8’)解码，那就必须以‘w’的方式写入文件。<br>
如果只是read()而不用encoding(‘utf-8’)进行编码，一定要以‘wb’方式写入

4. 爬虫 'utf-8' codec can't decode byte 0xbb in position 1054: invalid start byte<br>
如果python中所要处理的字符串中包含中文，那么最好要搞懂所用字符的编码，是gbk/gb2312/gb18030，还是utf-8，否则容易出现乱码，以及此处的语法错误。逐个试。 

# 2. 网络库
requests的使用<br>
req = request.get(url) <br>
str = req.text  # 返回字符串文本，可能是html形式,也可能是json形式<br>
如果是HTML格式，用XPath或者其他都行<br>
如果是json格式，用正则处理<br>

# 3.解析库
1. ## 正则
1. ## XPath的使用
1. ## BeautifulSoup的使用