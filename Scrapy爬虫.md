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
## 3.1正则
如果我们有一个字符串”a123b456b”，如果我们想匹配a和最后一个b之间的所有值而非a和第一个出现的b之间的值，可以用?来控制正则贪婪和非贪婪匹配的情况。<br>
可以使用findall配合正则表达式<br>
代码如下：<br>
`import re`<br>
`str = "a123b456b"`<br>
`pattern = re.compile()` <br>#正则,可以添加一个属性re.S，匹配任意字符，包括换行符。可以同时匹配不同的字符，贪婪模式加括号或不加。最终返回一个list，里面是元组。如：`</a>.*?star”>(.*?)</p>.*?resfda>(.*?)` ,这里同时匹配了两个，组成元组返回。<br>
- `print re.findall(r"a(.+?)b", str)`
等价于`re.findall(pattern,str)`
#输出['123']#?控制只匹配0或1个,所以只会输出和最近的b之间的匹配情况<br>
- `print re.findall(r"a(.+)b", str)`<br>
#输出['123b456']
- `print re.findall(r"a(.*)b", str)`<br>
#输出['123b456']

## 3.2 XPath的使用
1. 按层查找（定位）：/  从头开始如：/html/head/title
1. 提取标签中的文本内容：/逐层标签名/text()
1. 提取标签中的属性的值:@ 如：/a/@class
1. 寻找所有的标签：//
1. 定位：标签[@] 如：//li[@class='dfs']

## 3.3 BeautifulSoup的使用
`html=urlopen(url)`<br>
`bsObj=BeatuifulSoup(html,'lxml')`<br>
`find_all(name,attrs,recursive,text,**kwargs)`<br>
可以根据标签名，属性，内容查找文档
1. 寻找标签所有信息：bsObj.find_all('div')
1. 提取查到的所有的text='指定值'的文本：find_all(text='abc')
1. 提取指定属性的值所在标签的所有信息:find_all(attrs={'id':'dfg'})
1. 提取文本 bsObj.string

当find_ll返回一个列表a时，用`for i in a: print(i.string)`
而不用`for i in range(0,len(a)): print(a.string)` 很奇怪的...前者还是bsObj，后者只是字符串了，字符串没有string方法
解析json<br>
`import json`<br>
`jsobj = json.loads(response.body)`<br>
`comment = jsobj['comment']`<br>
`print(comment)`<br>
